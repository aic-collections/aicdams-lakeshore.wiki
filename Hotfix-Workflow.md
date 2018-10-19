The hotfix deployment process is very similar to the regular [[Release Workflow]], except that it branches off master and uses a different naming convention:

~~~
git checkout master
git pull
git checkout -b hotfix/x.y.z
git push origin hotfix/x.y.z
git checkout -b 1234_thing-you-need-to-fix
~~~

(make commits)

~~~
git push origin 1234_thing-you-need-to-fix
~~~

(make PR in Github for 1234_thing-you-need-to-fix into hotfix/x.y.z and merge when green)

~~~
bundle exec cap deploy staging BRANCH_NAME=hotfix/x.y.z
~~~

(test in staging)

Repeat above process, adding new commits to the hotfix branch, merging PRs, and deploying to staging until you're satisfied everything looks good.

When you're ready to deploy:

~~~
git checkout hotfix/X.Y.Z
git pull origin hotfix/X.Y.Z
git checkout master
git merge hotfix/X.Y.Z --no-ff
git push
git tag -a vX.Y.Z -m"Tagging x.y.z hotfix release"
git push --tags
bundle exec cap deploy master BRANCH_NAME=master
~~~

And lastly:

~~~
git checkout develop
git pull
git merge hotfix/X.Y.Z --no-ff
git push
git push origin :hotfix/X.Y.Z
~~~
