Zeek is a community project. It runs on the work of people who use it, understand it, and care about making it better, and that work takes many forms. Whether you want to share something you've learned, help a fellow practitioner get unstuck, or build something new on top of Zeek, there's a place for you here.

This guide walks through the ways people contribute to Zeek, roughly in order from lowest barrier to highest, so you can find the right starting point for where you are.

Ready to jump in? Join the [#contribute channel in Slack](http://zeek.org/slack) and check the pinned posts for current opportunities.

Before you contribute, familiarize yourself with our [AI Usage Policy](https://github.com/zeek/zeek/blob/master/AI_POLICY.md). It applies to code, documentation, and other contributions.

## Share your experience
One of the most useful things you can do for the Zeek community is show up and say what you're working on, what's confusing, or what you've figured out. If you've hit a problem and found a solution, someone else is probably dealing with the same thing. If you're stuck, asking in the [Zeek Slack](http://zeek.org/slack) is a genuine contribution—good questions surface gaps in documentation and capture the nuance of using Zeek in production.

If you’re not sure what to share, look at the [#topic-of-the-month channel](https://zeekorg.slack.com/archives/C09JEQJAW3G). Every month, we pick a topic and invite everyone to share examples of how they've approached it. These discussions tend to surface the kind of practical, real-world knowledge that doesn't make it into documentation, like deployment decisions, unique solutions, what actually works, and lessons learned.

## Answer questions
If you've been using Zeek for a while, your experience has value to people earlier in the learning curve. Answering questions in [Slack](http://zeek.org/slack) or on [our forum](https://community.zeek.org/) (even partially by simply pointing someone toward the right resource) keeps the community functional, reduces the load on the core team, and helps the next person with the same question find an answer.

## Testing and feedback
New releases and release candidates need people who will actually run them and report what happens. Testing doesn't require reading source code, but it does require running Zeek in a real environment and paying attention to whether things behave as expected. If something breaks, open a [GitHub issue](https://github.com/zeek/zeek/issues) with enough detail to reproduce it. If something changed in a way that wasn't clearly communicated, say so. That's useful feedback, and it helps the core team catch what a testing environment might miss.

For feedback on features under development, [our forum](https://community.zeek.org/) is the right place to raise it. For anything else, bring it to [Slack](http://zeek.org/slack).

If you want to go deeper, the Zeek Testing Group is a more structured way to get involved: members run pre-release versions on live traffic and report back to the core team.

[Join the Testing Group →](https://github.com/zeek/zeek/wiki/Testing-Group)

## Content
Our blog, YouTube channel, and workshops run on practitioner knowledge. Content that digs into how Zeek works, how it's deployed, or what you've built with it is exactly what these channels are built for.

Practical content is among the most useful things the community produces—this includes examples of real deployments, detection walkthroughs, and how-tos using Zeek. If you've already written something or given a talk you'd like amplified, that's welcome too.

[Content contribution guide →](https://github.com/zeek/zeek/wiki/Content-Contributions)

## Documentation
Zeek's documentation lives at [docs.zeek.org](https://docs.zeek.org/). If you find something that's wrong, missing, outdated, or harder to understand than it should be, that's a contribution waiting to happen. Documentation fixes follow the same process as code contributions: pull requests against the [zeek/zeek](https://github.com/zeek/zeek) repository.

If you're not sure a change is warranted, open an issue or raise it in Slack before investing time in a full pull request.

[Documentation contribution guide →](https://github.com/zeek/zeek/wiki/Documentation-Contributions)

## Packages
Zeek's package ecosystem extends what Zeek can do without requiring changes to the core. A package is a shareable, installable bundle of Zeek scripts—detections, protocol analyzers, log transforms, and more. If you've written something others might use, publishing it through the [Zeek Package Manager](https://packages.zeek.org/) makes it part of the ecosystem.

Packages are also a good on-ramp for people who want to contribute code but aren't ready to work in the Zeek core. Building and maintaining a package gives you hands-on experience with how Zeek works at a deeper level.

To get started, see the [package creation guide](https://docs.zeek.org/projects/package-manager/en/stable/package.html) in the Zeek documentation.

## Code
Core contributions to Zeek (new features, bug fixes, performance improvements) happen through pull requests against the [zeek/zeek](https://github.com/zeek/zeek) repository. The process involves opening an issue first to discuss the change, then submitting a pull request for review.

Core work involves C++ and Zeek's scripting language. If you're new to the codebase, issues tagged `good first issue` are a good starting point. To claim one, post a message in the #contribute channel on the [Zeek Slack](zeek.org/slack) with the issue number and someone on the team will assign it to you.

[Code contribution guide →](https://github.com/zeek/zeek/wiki/Code-Contributions)