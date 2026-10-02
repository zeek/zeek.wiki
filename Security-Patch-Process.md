This page describes the process for creating security patches in the zeek-security repo from the initial patch to merging it into the branch at release time. The first half applies to everyone working on security patches, while the second half only applies to the person doing release management.

### Patch PR

- Create a branch with a patch like with any other issue, preferably including a pcap and btest that reproduces the issue.
  - Use a branch name starting with the issue number for easier tracking.
  - Do not put the ticket number in the commit messages.
- Open a draft Github security advisory at [https://github.com/zeek/zeek/security/advisories](https://github.com/zeek/zeek/security/advisories) for the issue. Use the following guidance for the fields on the form:
  - **Summary**: A short one-to-line description of the issue. It doesn't have to extremely details, but enough to expand on the GHSA subject line. If the reporter of the issue doesn't have a GitHub username to link to, mention them here.
  - **Details**: What changes were made in the patch? If the patch adds any new constants or weirds, those should be spelled out
  - **Proof of Concept**: If a new python script, pcap, and/or btest were added, link to them here (a path to the file is fine). If none were added, explain why.
  - **Impact**: Is this a denial-of-service? An evasion? Can it be exploited via remote traffic? Something like "This is a denial-of-service risk due to the possibility of receiving these packets from remote systems". If you adjusted the severity for some reason, explain why here. For example, if you have an issue that's normally High, but the issue is in code that isn't enabled by default, it might be downgraded to a Medium.
  - **Affected products**:
    - **Ecosystem**: Set this to "Other" and put "zeek" in the text field.
    - **Package name**: Set this to "zeek" for most patches. If it's in some other repository (which we haven't actually had any of yet), we can name that here.
    - **Affected versions**: This should be the version that the bug was found in. It's possible that this is multiple versions, depending on what were the current releases at the time. This should be something like "<=8.0.9, <=8.2.1".
    - **Patched versions**: The versions that the patch will be included in. Again, something like "8.0.11, 9.0.1".
  - **Severity**: This should match the severity of the ticket.
  - **Credits**: If the reporter has a GitHub username, link to their account here and set the credit type field to "Reporter".
- Create a PR in zeek-security with the patch  
  - Add a link in the description to the GHSA created above. This should be done when the PR is opened, and not deferred until later.  
  - Link to the ticket being closed by the PR, either by mentioning it in the PR description or by finding it in the Development section in the sidebar.

### PR Reviews

- Two review approvals are needed for every PR for it to be considered fully approved.  
- Reviewing the existence/content of the GHSA is part of reviewing the PR. If a draft GHSA doesn’t exist for the PR, the PR cannot be approved.
- Once a PR has two approvals, mark the PR with the “PR: Ready to Merge” flag in the GitHub UI.

—-------------------------------------------—-------------------------------------------  
Everything after this point is done by the Release Manager  
—-------------------------------------------—-------------------------------------------

### Branch Prep for Security Releases

- Perform all of the branch prep for the upstream release branches before the rest of these steps (merging PRs from the patch-collection issue, updating docs, starting the release notes, etc). It makes rebasing later easier if needed.  
- Force-push the release branch in zeek-security to match the upstream version.  
- For each release being done, create a PR that includes all of the commits from the individual PRs that are marked with Ready To Merge. This is referred to as the “release-numbered PR” in the rest of this guide.  
  - These are typically on a branch named something like topic/\<user\>/\<version\>-patches, just for consistency.  
  - These PRs should be based on the release branch from upstream.  
  - The commits should be cherry-picked directly from the PRs, instead of merging the PRs with merge commits like we usually do. This keeps the end patch PR smaller and makes generating patches easier.  
  - These PRs should pass CI before merging them upstream.  
- These PRs can be rebased on the upstream release branch as needed.

### Create Patches and Notes for the PDG Before the Release

- The step below requires a fine-grained GitHub token with permissions to read security advisories. The permission in GitHub should read “Read access to metadata and repository advisories”. One does not exist at this time for zeek-bot, so create one for your user.  
- Run “zeek-aux/devel-tools/[ghsa-patch-notes.py](http://ghsa-patch-notes.py) \-l \-t pdf \-o pdg-notes.pdf”  
  - This generates the patch notes PDF for the PDG  
- Use the zeek-aux/devel-tools/[build-patch-files.sh](http://build-patch-files.sh) script to generate the patch files for the PDG. See the docs in that script for how to use it. This script should be run against the release-numbers PR branches.  
- If there are more than a handful of patches, zip the patches together by version number.  
- Release the PDF and the patch files to the PDG based on the Security Release Process document.

### Release Day

- Finish upstream branch prep, update zeek-security’s copy of the release branches one more time, and rebase the patch PRs one more time.   
  - This ensures that the security patches end up as one chunk in the commit tree at merge time.  
- Let CI finish running on at least the upstream release branch and the release-numbered  PRs before continuing.  
- Merge the release-numbered PRs from zeek-security directly into the upstream release branch  
  - Add zeek-security as remote named “security” into your zeek/zeek clone. This ensures that merged branches are named ‘security/topic/…’ which helps with consistency over time.  
- From here on, everything else happens in the upstream repository.  
- Regenerate the docs now that all of the security patches have been merged.  
- Run “[ghsa-patch-notes.py](http://ghsa-patch-notes.py) \-t news” and copy/paste the output into the proper section of NEWS for each release.  
- Update the contributors list in NEWS if needed.  
- Push the release branch and wait for CI to pass one more time.  
- Continue the rest of the release process as described in the release management documentation.

### Updating Master with Patches

- Merge the zeek-security PRs into upstream master like any other PR.  
- Update NEWS to include the patch notes from the above section for the next upcoming release.

### Post Release

- Update the release branches and master in zeek-security one more time.  
- Verify that all of the PRs in zeek-security were closed, including the release-numbered PRs.