# Pre-Commit

Runs our linters before committing and formats the code for us to check. If everything is fine, the changes from the formatter are staged and then committed. Pre-commit only checks changed files tracked by git.
**We also plan to add some rules to our commit messages!!! **

### to force a commit and skip pre-commit check:
`git commit --no-verify -m "Your commit message"`

# Linters
## python linter flake8
The config for the linter is defined in .flake8  
We ignore the following flags:
- E501: line too long
- F401: module imported but unused


