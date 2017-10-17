Follow these steps to develop, merge and deploy a regular release:

~~~
git checkout develop
git pull
git checkout -b x.y.z-release
git push origin x.y.z-release
git checkout -b topic
~~~

(make commits)

~~~
git push origin topic
~~~

(make PR in Github for `topic` into `x.y.z-release` and merge when green)

~~~
bundle exec cap deploy staging BRANCH_NAME=x.y.z-release
~~~

(test in staging)

Repeat above process, adding new commits to the release branch, merging PRs, and deploying to staging until you're satisfied everything looks good.

When you're ready to deploy:

~~~
git checkout x.y.z-release
git tag -a x.y.z -m"Tagging x.y.z release"
git checkout master
git merge x.y.z-release --no-ff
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
