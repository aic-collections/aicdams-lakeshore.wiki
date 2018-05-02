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
bundle exec cap deploy test BRANCH_NAME=x.y.z-release
~~~

(test in test environment)

Repeat above process, adding new commits to the release branch, merging PRs, and deploying to test until you're satisfied everything looks good. 

When all issues for the release are resolved and tested in test, the release is pushed to staging for QA:

~~~
bundle exec cap staging deploy BRANCH_NAME=x.y.z-release
~~~

After QA passes, the release is merged into master and deployed to production:

~~~
git checkout x.y.z-release
git checkout master
git merge x.y.z-release --no-ff
git tag -a x.y.z -m"Tagging x.y.z release"
git push
git push --tags
bundle exec cap production deploy BRANCH_NAME=master
~~~

And lastly:

~~~
git checkout develop
git pull
git merge x.y.z-hotfix-release --no-ff
git push
git push origin :x.y.z-hotfix-release
~~~
