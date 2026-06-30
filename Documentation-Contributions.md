Zeek's documentation lives at [docs.zeek.org](https://docs.zeek.org/). If you find something that's wrong, missing, outdated, or harder to understand than it should be, that's a contribution waiting to happen.

## What we're looking for
Corrections, clarifications, and additions to the documentation at [docs.zeek.org](https://docs.zeek.org/). This includes improvements like fixing a typo, clarifying a confusing explanation, or filling a gap you ran into yourself.

## The process
For small, single-file changes, you can complete the entire process in the GitHub UI:
1. Locate the file to edit. There's a one-to-one correspondence between URL paths on docs.zeek.org and files in the doc directory of the zeek repo. For example, the source for https://docs.zeek.org/en/master/install.html lives at https://github.com/zeek/zeek/blob/master/doc/install.rst. 

2. Enter edit mode by clicking the pencil icon in the top right, or press the `e` key.
<img width="659" height="152" alt="Screenshot 2026-06-30 at 3 35 31 PM" src="https://github.com/user-attachments/assets/08f1f7e1-d644-4d0b-847a-a7bc717b2fa0" />

3. Make your changes.

4. At the bottom of the page, create a new branch for your contribution and click "Propose changes."
<img width="1421" height="500" alt="Screenshot 2026-06-30 at 3 38 40 PM" src="https://github.com/user-attachments/assets/92dc0d8e-b762-4e0f-b0ce-9f8a03be3279" />

5. On the next screen, review the diff for any unintended changes and submit the PR.

6. Our CI will verify that the documentation builds successfully, and a member of the development team will pick it up from there.

For larger contributions or local edits, review our [Documentation Style and Conventions](https://github.com/zeek/zeek/wiki/Documentation-Style-and-Conventions) before you start. This covers reStructuredText formatting, Zeekygen comments, and Sphinx conventions. Then follow the same process as code contributions: open an issue or reach out in [Slack](http://zeek.org/slack) before investing time in a full PR.

## Not sure if a change is warranted?
Raise it in [Slack](https://zeek.org/community) or open a [GitHub issue](https://github.com/zeek/zeek/issues) before writing anything. Thank you for taking the time to help improve our docs!