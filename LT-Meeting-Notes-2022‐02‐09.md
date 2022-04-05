Meeting date: 2022/02/09

## Zeek Leadership Team Members

(bold indicates attendance)

* **Aashish Sharma, Lawrence Berkeley Lab**
* **Fatema Bannat Wala, ESnet**
* **Johanna Amann, ICSI/Corelight/Berkeley Lab (chair, Zeek merge-master)**
* Keith Lehigh, Indiana University
* Nick Turley, Brigham Young University
* **Robin Sommer, Corelight (Technical Lead Seat, Zeek merge-master)**
* Seth Hall, Corelight (Zeek merge-master)
* **Vern Paxson, Corelight & University of California at Berkeley (Founder Seat)**

## Guests

* **Christian Kreibich, Corelight (Zeek merge-master)**
* **Tim Wojtulewicz, Corelight (Zeek merge-master)**
* **Benjamin Bannier, Corelight (Spicy project merge-master)**


## Minutes

LT updates of activities:
* The LT provided a short update about the activities since the last meeting with the merge masters.

Training subgroup update:
* There are several trainings that are currently going through the Zeek approved framework process; details about them will be published on our webpage after they are approved.

Documentation team status, update, and future:
* There has been no documentation team meeting in 3 months; probably longer. We should try to restart these meetings, and to get the community more involved. Documentation could be a nice starting point for contributions to the Zeek ecosystem.
* In the current process, we are going over PRs and tagging them with either:
   * documentation needed
   * documentation done
* We are going to check if we explain anywhere how to get started writing documentation, and how all our documentation sources interact.
We will start regularly posting pointers to pieces missing from the documentation to the documentation group slack channel.

Zeek-agent:
* There now is a new [zeek-agent-v2](https://github.com/zeek/zeek-agent-v2) git repository. This is a from-scratch reimplementation, which focuses on the basic functionality with reduced complexity. 
* The idea is that people can just download it from our webpage, run the binaries, and start sending data to Zeek. For Zeek, there is just a package required.
* Only Linux/Mac OS are currently supported. We are interested in supporting Windows in the future. We need someone familiar with Windows development to help with this.
* On Mac OS you need an “entitlement” to use the endpoint protection API, which we just got. 
* Globbing is a new feature that the previous Zeek-agent did not support.
* Q: What does the agent do on the system?
   * There are a few tables that are exported. The agent can collect processes, users, list of files based on globs, it can read files (lines of text-files), system-logs through systemd, open sockets. 
   * Currently, most of the tables are snapshot based: on the Zeek side, you put in a standing query – like “select * from processor”. This is run every 30s, and then you get the diffs between the two subsequent snapshots as events. So - you, e.g., get a “new process” event. The disadvantage of this approach is that, while you can subscribe to table updates, you might miss short-duration events
   * Supporting lossless tables that capture all events will be added in the future, but needs more integration into system APIs which provide this data even for short-duration events. This kind of implementation is very OS-specific; the old agent used audit on Linux for this - which was one of its pain-points.
* Q: How far along is this?
   * It is testable. Just follow the README and install it – and you should end up with new logfiles.
   * One of the objectives for the new version was to be as low overhead as possible.
   * If no queries are running, the agent should in theory not use any resources.
* Q: How hard is it to support different Mac OS/Linux versions.
   * That should not be much of a problem for Linux. For Mac OS, it is Big Sur or newer. Not code-signed yet, so you need to jump through a few hoops to run it.

