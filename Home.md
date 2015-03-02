# Welcome to the owl wiki!

### git workflow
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
       *
