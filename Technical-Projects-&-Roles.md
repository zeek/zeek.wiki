Zeek is an active open source project that welcomes and encourages contributions from the community. As with most open source projects, active community members may expand their role over time as their involvement with Zeek grows. This document summarizes our policy for managing Zeek-related technical projects and roles. 

Looking for all the ways to contribute to Zeek? See the [Contribution Guide](https://github.com/zeek/zeek/wiki/Contribution-Guide).

## Types of Projects

We maintain a number of projects under the umbrella of [Zeek’s GitHub account](https://github.com/zeek). Generally, we distinguish between four types of projects:

1. **Zeek** itself is the main effort that most work goes into. The [Zeek code base](https://github.com/zeek/zeek) represents the heart of what we are about, and requires the most care to maintain its quality and technological edge.

2. **Core Components** are subprojects that, while developed in separate Git repositories, come included with the main Zeek distribution as submodules. Examples include Spicy, Broker and ZeekControl.

3. **Affiliated Projects** are standalone subprojects that are not part of the Zeek distribution. Examples include the Time Machine and the Zeek Agent, as well as Zeek packages maintained by the Zeek Project itself.

4. **Legacy Projects** are old projects that—for one reason or another—are no longer maintained. We keep them online to preserve their history, and also so that interested parties may pick up development again.

#### What’s the policy for adding new Core Components?

Core Components get added (and potentially removed) on demand as needed by the main Zeek repository, as determined by the Merge Masters (see below). All Zeek development policies and practices apply to the Core Components as well.

#### What’s the policy for adding new Affiliated Projects?

Affiliated Projects can be added on request by the Zeek community. Applications need to demonstrate:

* Strong overall fit with Zeek’s mission, clear utility for Zeek’s community, and a convincing argument for the benefit of becoming part of the Zeek umbrella.

* Commitment to active, ongoing maintenance; including designation of at least one maintainer who will be able to dedicate substantial time to the project.

* Commitment to engage with the Zeek community in support of the project.

* Willingness & ability to follow Zeek’s policies & guidelines, including in particular:

    * License all code under Zeek’s BSD license

    * Transfer ownership of the code base to the Zeek Project

    * Abide by Zeek’s [Code of Conduct](https://zeek.org/community-code-of-conduct/).

Applications for new Affiliated Projects require approval by a 2/3 majority of the Merge Masters and by a simple majority of the Zeek Leadership Team.

## Types of Technical Roles

We group contributors into a set of roles based on their degree of involvement with the project. We distinguish between the following roles:

* **Contributors** submit pull requests through GitHub, and interact with the team through the various channels we offer (GitHub issues, Slack, Discourse forum). Contributors with a consistent history of contributions to the project may gain additional access to project resources as required. This can, for example, include membership of the Zeek GitHub organization (for the ability to create topic branches in repositories), access to infrastructure (e.g. for testing), and access to non-critical Zeek credentials for 3rd-party services.

* **Merge Masters** (aka "committers") are responsible for the technical direction of the project. They make all technical decisions, and they have the responsibility to maintain Zeek’s technical quality and evolve its capabilities. Merge Masters have unrestricted commit privileges for Zeek and all Core Components, and they review & merge incoming contributions. They receive full access to all internal resources (security reports & solutions, Zeek infrastructure, project credentials, non-public communication channels). The Merge Masters strive to reach consensus for technical decisions. In the rare cases where they can’t, they decide with a 2/3 majority vote, rounding up for the minimum approvals needed (e.g., with 5 Merge Masters, 4 will need to agree).

In addition, we sometimes designate additional **Independent Maintainers** helping us to maintain particular Core Components or Affiliated Projects (but not Zeek itself). This is a role that’s orthogonal to the others: Independent Maintainers might wear other Zeek hats as well, but that’s not required if they have specific skills, or time, to contribute. This may in particular include external contractors engaged by organizations willing to commit resources to Zeek. Similar to other contributors, Independent Maintainers receive privileges on an as-needed basis, delegated by the Merge Masters. Typically, they receive master commit privileges for the corresponding subprojects (because otherwise they could just operate as Contributors).

#### How do I become a Contributor?

That’s easy: open pull requests on GitHub against any of the Zeek repositories. If you are looking for something to work on, go through [the open tickets](https://github.com/zeek/zeek/issues). Filter for "[good first issue](https://github.com/zeek/zeek/issues?q=is%3Aissue+is%3Aopen++label%3A%22good+first+issue%22+)" to see some starting points for people new to the code base. Ask if you have any questions.

If you demonstrate a substantial, ongoing commitment to the Zeek Project, we might give you additional access to project resources as needed.This can include membership of the Zeek Github organization (to enable the creation of topic branches), access to testing machines, or services used by the project.

In exceptional cases, we might already give such access in anticipation of upcoming work, such as when starting to dedicate substantial time to working on Zeek, or becoming a maintainer for a Core Component.

Access to project resources is managed by the Merge Masters.

#### How do I become a Merge Master?

The key to becoming a Merge Master is gaining the trust of the existing set of Merge Masters, both technically and culturally. On the technical side we require strong, public evidence of (1) the necessary skill set, demonstrated through a substantial track record of high quality contributions to different parts of the Zeek code base; and (2) sound technical judgement that aligns with the mission of the project. On the cultural side, we look closely at the tone & substance of the candidate’s interactions with different parts of the Zeek community, including strictly abiding by our [Code of Conduct](https://zeek.org/community-code-of-conduct/). We also expect candidates to demonstrate a long-term commitment to working on Zeek.

To become a Merge Master, you must have been a highly active contributor for at least six months. An existing Merge Master must sponsor your application. A 2/3 majority of all current Merge Masters must approve, and a simple majority of the Zeek Leadership Team must sign off.

If an existing Merge Master can no longer maintain their active commitment to the Zeek Project, fails to abide by our Code of Conduct, or otherwise loses the trust of their peers, they can be removed from their role by the Zeek Leadership Team through a 2/3 majority.