# Welcome to the owl wiki!

### git workflow
   * git clone https://github.com/xju2/owl.git
   * git checkout -b develop origin/develop
   * git checkout -b czyi develop
   * work on the features/projects as usual
     * git status
     * git add <some-file>
     * git commit
   * after some time, feel like it's ready to push to develop:
     * git pull origin develop
     * git checkout develop
     * git merge czyi
     * git push
     * git branch -d czyi
   * repeat the cycle again and again until to publish a release:
     * git checkout -b release-0.1 develop
       * to clean up the release, test everything, update the documentation and any other kind of preparation.
     * git checkout master
     * git merge release-0.1
     * git push
     * git checkout develop
     * git merge release-0.1
     * git push
     * git branch -d release-0.1
     * git tag -a 0.1 -m "Initial public release" master
     * git push --tags
