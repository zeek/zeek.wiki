The Zeek project officially supports a range of platforms and current releases. As a rule of thumb, we aim to support at least the two most recent stable releases actively supported on a given platform, and we strive to support freely available long-term support (LTS) versions. Specifically: 

| Platform | Policy | Schedule References |
|----------|--------|---------------------|
| CentOS / CentOS Stream  | Current release and prior one still receiving maintenance updates<sup>[1](#fn1)</sup> | [wiki.centos.org](https://wiki.centos.org/About/Product), [www.centos.org](https://www.centos.org/centos-stream/) |
| Debian   | Current release and prior LTS one | [wiki.debian.org](https://wiki.debian.org/DebianReleases#Production_Releases), [wiki.debian.org](https://wiki.debian.org/LTS) |
| Fedora   | Current release and 1-2 prior supported ones <sup>[2](#fn2)</sup> | [wikipedia.org](https://en.wikipedia.org/wiki/Fedora_version_history) |
| FreeBSD  | Current and previous release at latest `releng` version | [cirrus-ci.org](https://cirrus-ci.org/guide/FreeBSD/), [wikipedia.org](https://en.wikipedia.org/wiki/FreeBSD_version_history), [freebsd.org](https://www.freebsd.org/security/#sup) |
| MacOS    | Current and previous release as supported by Cirrus CI <sup>[3](#fn3)</sup> | [cirrus-ci.org](https://cirrus-ci.org/guide/macOS/), [wikipedia.org](https://en.wikipedia.org/wiki/MacOS_version_history) |
| OpenSUSE Leap | Current release and prior one on regular support | [wikipedia.org](https://en.wikipedia.org/wiki/OpenSUSE_version_history)
| Ubuntu   | Current release and prior ones on Standard Support | [wiki.ubuntu.com](https://wiki.ubuntu.com/ReleaseTeam) |

<sup><a name="fn1">_1_</a>: CentOS 8 EOL'd earlier than expected, at the end of 2021, due to the [shift to CentOS Stream](https://blog.centos.org/2020/12/future-is-centos-stream/). We've adopted that shift.</sup>
<br/>
<sup><a name="fn2">_2_</a>: Fedora releases every 6 months and maintains for 13, so it has 2-3 currently maintained releases; 3 during the 1-month overlap window, 2 otherwise.</sup>
<br/>
<sup><a name="fn3">_3_</a>: According [Cirrus CI](https://github.com/cirruslabs/cirrus-ci-docs/issues/726), images older than Catalina aren't available, but they have started persisting images going forward.</sup>

For details on individual operating system versions, please consult our [OS support matrix](https://github.com/zeek/zeek/wiki/Zeek-Operating-System-Support-Matrix).

To build Zeek on one of the above platforms, please consult our [CI setups](https://github.com/zeek/zeek/tree/master/ci) for platform-specific requirements. For Linux distros our Dockerfiles show required packages and configuration steps, and for VM images (FreeBSD & macOS) the `prepare.sh` scripts contain the same.

Platform support goes both ways: if you're using a supported platform, Zeek will build and function as expected. Conversely, we refrain from using features (such as recent C++ or Python language features) that are _not_ provided on all of the currently supported platforms. Put simply: if it works with all platforms in our CI, we may end up using it, and won't use it otherwise.

To track current versions, we maintain a release calendar in [Google Calendar](https://bit.ly/zeek-os-calendar-google) and [iCal](https://bit.ly/zeek-os-calendar-ical) formats.

External resources that might help automate this in the future:
- https://github.com/endoflife-date/endoflife.date