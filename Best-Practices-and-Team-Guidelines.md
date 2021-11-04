# Overview
Documentation of Code Review best practices for team members to reference. Referencing this documentation before opening pull requests will help keep work moving along smoothly.

## Coding
* Use descriptive naming for all variables, methods, etc.
* Code should be self documenting. Use comments for complex code, but otherwise your code should be readable.
* Ensure proper indentation.
* Removed any commented out code 

## Pull Requests
* Do not commit any binary/generated files, such as logs, in your Pull Request.
* Make sure to pull latest from `master `branch and merge `master `into your working branch before opening a Pull Request.
* * Ensures that merge conflicts are resolved before Code Reviews. Another way for us to ensure we protect our master branch.
* Give a descriptive but concise synopsis of the branch in your pull request.
* Respond to comments to acknowledge and follow-up when required changes are made.

## Branching
### Bugs
* When fixing a bug, open a new branch named 'bug/[name]' and insert a relevant name to the branch.
* When opening a pull request for a bug, give your pull request the title 'BUG: [issue]' where [issue] describes the issue that is being resolved.
* Label your pull request with the 'Bug' label.

### Updates
* When updating a feature, open a new branch named 'update/[feature]' where [feature] is the name of the feature you are updating.
* When opening a pull request for an update, give your pull request the title 'UPDATE: [feature]' where [feature] is the feature you are updating.
* Label your pull request with the 'Enhancement' label
