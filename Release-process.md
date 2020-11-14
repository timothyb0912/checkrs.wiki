# Development
- Before making edits, open an issue describing the problem that one will be working on.  
Use one issue per problem, and create multiple issues to represent multiple problems.
- Open a feature branch to store one's edits to address the created issues.  
Use the command `git flow feature start <branch-name>` to open the branch.
- Track one's edits with git commits.
- Once one is done with one's edits, open a pull request on Github to merge the branch's edits into `develop`.
- Once all tests have passed and the pull request is approved,  
run `git flow feature finish --squash <branch-name>` to merge the branch and close the pull request.
- Run `git push origin develop` to push the local merges to github.
- Close the corresponding issue on github.

# Packaging
- Ensure you've finished merging all changes to the `develop` branch.
- Preview the new version number with `bump2version --dry-run --verbose --current-version <current-version> patch src/checkrs/__init__.py`
Note that the current version number can be viewed in `src/checkrs/__init__.py`
- Create a release branch with `git flow release start <new-version>`
- Push the release branch to Github's remote origin branch with `git flow release publish <new-version>`
- View Changelog additions for the release with `towncrier --draft`
- Make CHANGELOG edits by running `towncrier` at the command line.
- Refine and commit the CHANGELOG edits.

# Publishing
- Open a pull request for the release. Point the branch at `stable` as the comparison branch.
- On the `release/<new-version>` branch, run `flit publish` at the command line.
- After the package has been uploaded to PyPI, finish the release with
```
git flow release finish --squash <new-version>
git push origin --tags
```