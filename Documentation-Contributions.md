Zeek's documentation lives at [docs.zeek.org](https://docs.zeek.org/). If you find something that's wrong, missing, outdated, or harder to understand than it should be, that's a contribution waiting to happen.

## What we're looking for
Corrections, clarifications, and additions to the documentation at [docs.zeek.org](https://docs.zeek.org/). This includes improvements like fixing a typo, clarifying a confusing explanation, or filling a gap you ran into yourself.

## The process
For small, single-file changes, you can complete the entire process in the GitHub UI:
1. Locate the file to edit. There's a one-to-one correspondence between URL paths on docs.zeek.org and files in the doc directory of the zeek repo. For example, the source for https://docs.zeek.org/en/master/install.html lives at https://github.com/zeek/zeek/blob/master/doc/install.rst. 

2. Enter edit mode by clicking the pencil icon in the top right, or press the `e` key.

![Screenshot_20230106_132534](https://user-images.githubusercontent.com/493785/211102885-19994581-027d-4e2d-89da-6b5db4dfd88e.png)

3. Make your changes.

4. At the bottom of the page, create a new branch for your contribution and click "Propose changes."

![Screenshot_20230106_131924](https://user-images.githubusercontent.com/493785/211102503-175a3731-e8ff-4938-947e-2bc113bbca09.png)

5. On the next screen, review the diff for any unintended changes and submit the PR.

6. Our CI will verify that the documentation builds successfully, and a member of the development team will pick it up from there.

For larger contributions or local edits, review our [Documentation Style and Conventions](https://github.com/zeek/zeek/wiki/Documentation-Style-and-Conventions) before you start. This covers reStructuredText formatting, Zeekygen comments, and Sphinx conventions. Then follow the same process as code contributions: open an issue or reach out in [Slack](http://zeek.org/slack) before investing time in a full PR.

## Not sure if a change is warranted?
Raise it in [Slack](https://zeek.org/community) or open a [GitHub issue](https://github.com/zeek/zeek/issues) before writing anything. Thank you for taking the time to help improve our docs!