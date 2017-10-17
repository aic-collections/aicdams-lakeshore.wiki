The hotfix deployment process is very similar to the regular [[Release Workflow]], except that it branches off master and uses a different naming convention:

~~~
git checkout master
git pull
git checkout -b x.y.z-hotfix-release
git push origin x.y.z-hotfix-release
git checkout -b thing-you-need-to-fix
~~~

(make commits)

~~~
git push origin thing-you-need-to-fix
~~~

(make PR in Github for thing-you-need-to-fix into x.y.z-hotfix-release and merge when green)

~~~
bundle exec cap deploy staging BRANCH_NAME=x.y.z-hotfix-release
~~~

(test in staging)

Repeat above process, adding new commits to the hotfix branch, merging PRs, and deploying to staging until you're satisfied everything looks good.

When you're ready to deploy:

~~~
git checkout x.y.z-hotfix-release
git tag -a x.y.z -m"Tagging x.y.z hotfix release"
git checkout master
git merge x.y.z-hotfix-release --no-ff
git push
git push --tags
bundle exec cap deploy master BRANCH_NAME=master
~~~

And lastly:

~~~
git checkout develop
git pull
git merge x.y.z-hotfix-release --no-ff
git push
git push origin :x.y.z-hotfix-release
~~~
