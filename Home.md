Hi everyone. This page aims to give a short but succinct guide on how to format our issues, commits, and pull requests so that we can stay organized and quickly deal with bugs and problems as they arise.

***

## Issues
Check issues often to see if there is an open task that needs to be worked on.

### Creating Issues
Create a descriptive title for the issue or task at hand. Add relevant information to the description. [Optional] Assign to teammate or yourself to work on.

### Addressing and Closing Issues
When addressing tickets, please name the branch as **issues/[Issue Number]** (ex. **issues/4**). This way, we can easily match up issues to relevant branches. Use Slack or the issue board to communicate problems and details while working on issues.

When closing requests, please describe any problems or notables in the request. Close ticket afterwards.

## Commits
Please make **descriptive commit messages** that describes what work has been done. Preferably, please write commit messages in the imperative or present tense.

Try to *add only the files that you are working on* so as to limit the number of conflicts.

## Coding Best Practices
Please follow these practices to keep code tidy between each of us.

### HTML
_To be updated as we are using Foundation CSS for the first time. Please use best judgement in the meantime._

### CSS
* **kebab-case** for naming classes and IDs.
* Try to keep "sections" of CSS together for easy comprehension.
* Consider using "variable" names for primary colour, secondary colour, tertiary colour etc.
* Comment lots!

### JS
* **camelCase** for variable and function naming.
* Keep logical "blocks" of code together for easy comprehension.
* Be mindful of changing variable names or adjusting functions that you are not directly working on. Communicate with partners.
* Comment lots!

## Branch Management
**main** will be our release branch. Typically, we will not update this branch except for major development milestones.  

**develop** will hold our development build. Make sure to fetch and pull from this branch often. Merge branches to this branch. App will be deployed from this branch until a releasable build is on main.  

**issues/[Issue Number]** will be our feature branches. Please use this format so that we can easily relate issues to development branches. Old issues will be deleted and pruned to keep our project tidy.  
Example branch name:  issues/4  
Example related issue: https://github.com/uoft-project1-group6/cocktail-map/issues/4  
Note how the end of the link is the issue number.  