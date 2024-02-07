We track our development roadmap through projects of the [Github Zeek organization](https://github.com/orgs/zeek):

- [Zeek 6.1](https://github.com/orgs/zeek/projects/13)
- [Zeek 6.2](https://github.com/orgs/zeek/projects/16)
- [Zeek 7.0](https://github.com/orgs/zeek/projects/17)

Notes about our project maintenance:
- The development team gets together at around the beginning of each release cycle to plan and review feature work for the upcoming releases. 
- We maintain organization-level projects to accommodate Zeek's complex repository structure. This allows us to view work going on in the various projects (Zeek itself, Spicy, the package manager, etc) in one place.
- This also means we cannot rely on Github's milestones, which only apply to individual repositories, to track everything going into a given Zeek release. Instead, we create a new project for each upcoming Zeek release.
- The team reviews release status roughly every two weeks.
- We maintain boards for the main release lines (`x.y`), not for every patch release.
- The project boards _do not_ cover every single issue or PR merged for a given release; it would clutter the boards too much to do so. We aim to cover all planned work, plus any work that gets called out in our `NEWS` file, i.e., the release notes.
- This implies that at the end of release a board covers both planned and unplanned work. We may add further labeling in the future to preserve the distinction.
- When an issue slips, we do not remove it from the current release's board; we add it to the next planned release.
- We often don't include external contributions (i.e., work in repos outside of the Zeek organization) for which we haven't yet received a PR. So depending on what people are working on externally, there may be more going into a release than you can immediately see through the project.

The boards therefore serve as an incomplete indicator of what the team is going to work on in the near-to-mid future. That said, please keep in mind that nothing's cast in stone here; we may add more to a release as a development cycle progresses, or bump items to later versions if priorities change.

If you are working on a contribution, please make sure to read our [Contribution Guide](https://github.com/zeek/zeek/wiki/Contribution-Guide).