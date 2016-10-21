
# Git Workflow
_Version 0.1_

## Keep Develop up to date
1. Consistently pull from origin/develop to your local develop
2. Merge develop into your working branches

## Creating working branches
1. There are multiple types of working branches, whose names should follow the form: {branch_type}/{short description}
   * feature
   * bugfix
   * chore

## Creating a a pull request
1. Switch to the develop branch
2. Make sure develop is up to date (pull)
3. Merge develop into your working branch
4. Handle merge conflicts
5. Squash commits by rebasing
6. Push to remote/{your_branch_name}
7. Create pull request from your branch to develop