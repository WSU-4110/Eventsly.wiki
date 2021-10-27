# Overview
Documentation of Code Review best practices for team members to reference. Referencing this documentation before opening pull requests will help keep work moving along smoothly.

## Coding
* Use descriptive naming for all variables, methods, etc.
* Code should be self documenting. Use comments for complex code, but otherwise your code should be readable.

## Pull Requests
* Do not commit any binary/generated files, such as logs, in your Pull Request.
* Remove any commented-out code before opening a Pull Request
* Make sure to pull latest from Master branch and merge Master into your working branch before opening a Pull Request.
* * Ensures that merge conflicts are resolved before Code Reviews. Another way for us to ensure we protect our master branch.
* Give a descriptive but concise synopsis of the branch in your pull request.
* Respond to comments to acknowledge and follow-up when required changes are made.

## Bug Fixing
* When fixing a bug, open a new branch named bug/[name] and insert a relevant name to the branch.
* When opening a pull request for a bug, give your pull request the title 'BUG: [issue]' where [issue] describes the issue that is being resolved.
* Label your pull request with the 'Bug' label.

