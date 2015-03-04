In this page, we described the mandatory workflow, which is called GitFlow. Details are [Here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).
   * git clone https://github.com/xju2/owl.git
   * git checkout -b develop origin/develop
   * git checkout -b _czyi_ develop
   * work on the features/projects as usual
     * git status
     * git add <some-file>
     * git commit
   * after some time, feel like it's ready to push to develop:
     * git pull origin develop
     * git checkout develop
     * git merge _czyi_
     * git push
     * git branch -d _czyi_
   * repeat the cycle again and again until to publish a release:
     * git checkout -b _release-0.1_ develop
       * to clean up the release, test everything, update the documentation and any other kind of preparation.
     * git checkout master
     * git merge _release-0.1_
     * git push
     * git checkout develop
     * git merge _release-0.1_
     * git push
     * git branch -d _release-0.1_
     * git tag -a 0.1 -m "Initial public release" master
     * git push --tags
