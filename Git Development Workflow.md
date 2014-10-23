### Overview
This page describes "how we git". It's very important that you follow the right workflow.

### Git branching model

There are two primary branches in use:
* `master` branch is used only for deploying to AWS-Production, therefore it should always be in a production-ready state.
* `develop` branch should always have the latest delivered development changes for the next release. Ideally it's also stable and production0-ready.

For most developers, you should never commit directly to either `master` or `develop`! Instead, use branches per each feature you work on (the pink dots in the diagram), and pull requests to request to merge them back to develop (yellow dots).

### Branching and Pull Request Workflow

![Git Workflow](http://i.imgur.com/xV36TQE.png)

### Git conventions

#### Branch naming
For branches, use the following naming conventions:
* "feature/1234-new-feature"
* "refactor/1234-old-feature"
* "fix/1234-crazy-bug". 

Where "1234" is the issue number you are working on.

e.g. "feature/1534-search-by-district".

#### Commit messages
Start descriptions with one of these words:
* Added
* Removed
* Updated
* Refactored
* Fixed

Example: "Removed media macros."

Where relevant, include a reference to the GitHub issue which it closes. For example: "Removed media macros. Closes #36". By including such a reference to the GitHub issue, it will be automatically closed in GitHub as soon as the commit makes it into the `master` branch.

### Merging code

#### Pull requests

Pull requests should be used prior to merging any major changes to `develop` or `master`. Pull requests to `develop` shall be reviewed by @kayoub5 for technical validation and @rarkins for UI and if it meets requirements. 