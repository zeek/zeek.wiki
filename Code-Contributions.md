The best part of open source code is that anybody can help move it forward. We appreciate any contributions to Zeek, from tiny tweaks to major parts of functionality. In the following we summarize some guidelines for making sure we will be able to integrate your code into Zeek quickly.

## What we're looking for
Bug fixes, performance improvements, new features, and architectural changes to the [zeek/zeek](https://github.com/zeek/zeek) repository. Core work involves C++ and Zeek's scripting language.

## The process
The right starting point depends on the size of your change.

For small fixes or enhancements, go ahead and open a pull request directly.

For larger contributions, coordinate with the team before you start. This includes:
* Major new functionality
* Architectural changes
* Anything touching a large part of the codebase

The earlier you get feedback, the more likely your contribution will land. 

Start with a short informal summary in the [#development channel](https://zeekorg.slack.com/archives/CTGDG83B8) in Slack. If the discussion is encouraging, open a GitHub issue to track the work and assign it to yourself. From there, put together a short proposal covering your motivation, approach, and anticipated implementation—either in the issue itself or in a linked document. Once there's agreement, the path to merging tends to go smoothly.

**When you're ready to submit:**
1. Fork the relevant repository, make your changes in a branch, and open a PR against the upstream repository.

2. Include a summary of your changes in the PR description and reference any related GitHub issues.

3. Make sure your changes merge cleanly into the current master branch. If your fork is out of sync, rebase before submitting. [GitHub's rebase documentation](https://docs.github.com/en/get-started/using-git/about-git-rebase) is a good reference if you haven't done this before.

4. For small changes, squash into a single commit. For larger changes, break your work into logical units that can be reviewed independently. The easier it is to review, the faster we can merge. See [GitHub's documentation on squashing commits](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits) if you need a refresher.

5. If your change spans multiple repositories, submit a separate PR for each and cross-link them in the comments.

When we merge your contribution, we'll credit you by name in the CHANGES file. 🎉

## Not sure where to start?
Look for issues tagged `good first issue` [here](https://github.com/zeek/zeek/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22). Before you start working on it, please claim the issue by posting a message in the [#contribute channel](https://zeekorg.slack.com/archives/CTGDG83B8) in [Slack](zeek.org/slack) with the issue number and someone from the team will assign it to you. This helps us make sure each issue goes to someone who's invested in seeing it through. We look forward to seeing your contributions to the project!