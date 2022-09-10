# Contributing to Company of Heroes 2: Battlegrounds
We want to make contributing to this project as easy and transparent as possible, whether it's:
* Reporting a bug
* Proposing new features
* Submitting a fix
* Implementing new features

## For Community
### Reporting a bug
We use GitHub issues to track bugs. Report a bug by [opening a new issue](https://github.com/JustCodiex/coh2-battlegrounds/issues/new/choose) and selecting **Bug report**; it's that easy!

### Proposing new features
We use GitHub issues to track feature request. You can propose a feature by [opening a new issue](https://github.com/JustCodiex/coh2-battlegrounds/issues/new/choose) and selecting **Feature request**.

## For Developers
We recommend these tools: 
* Visual Studio 2022 (with all .NET packages)
* GitHub Desktop (you can also use git control in VS22 or the command line)

### General workflow
1. Fork this repository
2. Get a local copy of the forked repository
3. Create a branch with a descriptive name (i.e. readme-typo-fix or new-sov-units)
4. Make your changes and push them to the forked repository
5. [Create a pull request](https://github.com/JustCodiex/coh2-battlegrounds/compare) and click **compare across forks**
6. In the "base branch" drop-down menu, select the branch of the upstream repository you'd like to merge changes into
7. In the "head fork" drop-down menu, select your fork, then use the "compare branch" drop-down menu to select the branch you made your changes in
8. Type a title and description for your pull request
9. Click **Create Pull Request**

### Tuning pack
_**IMPORTANT:**_ Before opening the tuning mod with the mod editor, change the UCS file encoding to `UTF-16 LE` (most text editors can do this). This is only really needed if working with locale stuff. Remember to change the encoding back to `UTF-8` before pushing to the repository.

Any changes made in the tuning mod are not detected automatically by the app (but still work ingame). You will need to run the [Battlegrounds console tool](https://github.com/JustCodiex/coh2-battlegrounds/wiki/Battlegrounds-Console-Tool).