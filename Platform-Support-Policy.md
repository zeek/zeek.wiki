The Zeek project officially supports a range of platforms and current releases. As a rule of thumb, we aim to support at least the two most recent stable releases actively supported on a given platform, and we strive to support freely available long-term support (LTS) versions. Specifically: 

| Platform | Policy | Schedule References |
|----------|--------|---------------------|
| CentOS Stream  | Current release and prior one still receiving maintenance updates<sup></sup> | [wiki.centos.org](https://wiki.centos.org/About/Product), [www.centos.org](https://www.centos.org/centos-stream/) |
| Debian   | Current release and prior LTS one | [wiki.debian.org](https://wiki.debian.org/DebianReleases#Production_Releases), [wiki.debian.org](https://wiki.debian.org/LTS) |
| Fedora   | Current release and 1-2 prior supported ones <sup>[1](#fn1)</sup> | [wikipedia.org](https://en.wikipedia.org/wiki/Fedora_version_history) |
| MacOS    | Current and previous release as supported by Circle CI <sup>[2](#fn2)</sup> | [circleci.com](https://circleci.com/developer/machine/image/xcode), [wikipedia.org](https://en.wikipedia.org/wiki/MacOS_version_history) |
| OpenSUSE Leap | Current release and prior one on regular support | [wikipedia.org](https://en.wikipedia.org/wiki/OpenSUSE_version_history)
| Ubuntu   | Current release and up to two LTS ones on Standard Support <sup>[3](#fn3)</sup> | [wiki.ubuntu.com](https://wiki.ubuntu.com/ReleaseTeam) |

<sup><a name="fn1">_1_</a>: Fedora releases every 6 months and maintains for 13, so it has 2-3 currently maintained releases; 3 during the 1-month overlap window, 2 otherwise.</sup>
<br/>
<sup><a name="fn2">_2_</a>: CircleCI identifies available macOS releases via xcode version numbers.</sup><br/>
<sup><a name="fn3">_3_</a>: During time windows where Ubuntu maintains three LTS releases on standard support, we do not officially support the oldest. Zeek should build fine on those, though, and any requirements for newer toolchain components should be easy to provide.</sup>

For details on individual operating system versions, please consult our [OS support matrix](https://github.com/zeek/zeek/wiki/Zeek-Operating-System-Support-Matrix).

To build Zeek on one of the above platforms, please consult our [documentation](https://docs.zeek.org/en/current/building-from-source.html) and the [CI setups](https://github.com/zeek/zeek/tree/master/ci) for platform-specific requirements. For Linux distros our Dockerfiles show required packages and configuration steps, and for VM images (FreeBSD & macOS) the `prepare.sh` scripts contain the same.

With Zeek 9.0 we ended full support for FreeBSD due to a lack of suitable CI providers. As with OpenBSD, our support for FreeBSD remains best-effort and we're happy to accept patches and reports of breakage.

Platform support goes both ways: if you're using a supported platform, Zeek will build and function as expected. Conversely, we refrain from using features (such as recent C++ or Python language features) that are _not_ provided on all of the currently supported platforms. Put simply: if it works with all platforms in our CI, we may end up using it, and won't use it otherwise.