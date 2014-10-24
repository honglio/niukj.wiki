### Preparation
* Clone the code or update (sync/pull) with GitHub for Mac/Windows. In particular, make sure you have the latest copy of `develop` branch. 
* Decide 1 or 2 GitHub Issues to work on at a time. Look for the highest priority ones in Ready state which are not assigned to anyone else. Here is a shortcut to view all unassigned issues in Ready state: https://github.com/honglio/niukj/issues?q=is%3Aopen+label%3A2-Ready+no%3Aassignee. First, look for any with label `pri0-blocker`, then remove that label and look at `pri1-critical`, etc. You can further filter by looking for ones by type, e.g. `#nodejs`, or `#frontend`.

### Clarification
* If you have any questions about the requirements, or the description is too short, then add a comment inside the Issue before you assign it to yourself and start working. i.e. clarify if you need to. If you're satisfied with the clarification, then continue. Otherwise, solve a different issue first.
* It's recommended that before you start, you describe the requirements in your own words and wait for @honglio to clarify them. e.g. something like "I understand that you need me to add a new SVG to the icon font and then link it in the footer jade so that it appears in every page with the description 'foo'"
* For the issue(s) you will work on, make sure they are assigned to you in GitHub. Then, update their label to `3-Working` and remove the previous label (e.g. remove `2-Ready`). 

### Research
* Do not jump into implementation unless it's a one-liner. Instead, research the best way to solve it.
* In particular, look for libraries which can help, or best practices, or reference code from authoritative sites like Smashing Magazine or Codrops. Also consider Codepen.io
* If there is more than one library to choose from, evaluate them all and ask for a second opinion if necessary.
* Once you have done the research, state in the issue what you researched and how you plan to implement it (e.g. you considered 5 libraries, library 3 was the best, so using that along with a howto guide found on Smashing Magazine site).
* Wait for confirmation/approval from @honglio or @happiowl

### Implementation
* Now you can work on the issue, editing code, adding code, etc.
* Create a branch as per the [branch guidelines](https://github.com/honglio/niukj/wiki/Git-Development-Workflow#branch-naming)
* "Commit" your code to your branch, describing the changes in detail (Added this, or changed this, etc)
* If your commit is the last one to solve the issue, then at the bottom of your commit description you add the phrase "Closes #1234" where 1234 is the number of the issue it would close. This will *not* immediately close the issue, but once your code is eventually merged into `develop` branch, then the issue will be closed for you.

### Review
* Once your code is complete and you have tested it, you need to push a copy of your branch to the GitHub server. In the GitHub GUI they refer to this as "publishing" your branch (or syncing it, in GitHub client terms). It's best to only do this once your branch is ready for review and testing.
* Update the Issue "label" to say `4-Review` and remove the `3-Working` label. 
* Once your branch is published to GitHub, go to https://github.com/honglio/niukj/compare then keep `develop`on the left and select your branch on the right. This will load up the draft Pull Request.
* Scroll down and review all the highlighted changes to make sure you are happy with them.
  - If you're not happy, then simply close the page and go back to editing the code. Then sync your branch again before going back to https://github.com/honglio/niukj/compare
  - If you're happy with the changes, then click "Create Pull Request"
* In the Pull Request creation page, summarize again what the changes do, and also how someone else could test/verify your work. Follow the template described in [[Pull Request template|Pull Request template]] Then submit.
* Update the label of the newly created Pull Request to be `2-Ready`. i.e. the issue should be in state "Review" but the Pull Request is "Ready".
* Set the Pull Request priority (label) to be the same priority as the issue you were working on.
* If the change should require review from @honglio for look and feel or other issues, assign it to him. Otherwise, if the issue is just backend-related and only needs code checking before merge then assign to @happiowl
* The pull request reviewer may make comments in general, or about specific lines. You should receive notifications of these and can comment back either via email or the web interface.
* If you need to make more changes after the review, you can edit the code and sync it. The same Pull Request can remain open, because it will automatically display the latest code you have sync'd to the server. i.e. do not close the pull request and do not create a new one. The existing one will receive all changes you make to the same branch.

### Finishing
* Eventually, the reviewer will approve the Pull Request, which will merge the code to `develop` plus automatically close your Issue, assuming you added the "Closes #1234" description in a commit as described earlier. Once a pull request is approved, you don't have to do anything more. i.e. do not close the issue yourself.