The following table shows Zeek's operating system support using the default
toolset of the OS. It reflects our
[platform support policy](https://github.com/zeek/zeek/wiki/Platform-Support-Policy).
It also shows if we perform CI tests against the OS, and if
we provide [binary packages using the OpenSuse Build Service](https://github.com/zeek/zeek/wiki/Binary-Packages) for it.

For columns with "*", see notes below. For Linux systems, the listed compiler
version is the default compiler installed by the OpenSuse Build service; for
FreeBSD it is the version shipped with the OS; for macOS it is the current
version that comes with XCode (note that Apple's custom ``clang`` uses a
different version scheme than upstream llvm/clang, but the version it's derived
from can be found in [this table](https://en.wikipedia.org/wiki/Xcode#Version_comparison_table)).

| Operating System   | EOL       | Extended Support | Zeek Support             |CI|OBS                 | Compiler                 |
|--------------------|-----------|------------------|--------------------------|--|--------------------|--------------------------|
|CentOS 9 Stream     |2029-12-31 |                  |✓                         |✓ |                    |GCC 14.3.1                |
|CentOS 10 Stream    |2027-12-31 |                  |✓                         |✓ |                    |GCC 11.2.1                |
|Debian 11           |2024-07    |2026-06           |                          |  |✓                   |GCC 10.2.1                |
|Debian 12           |2026-06    |2028-06           |✓                         |✓ |✓                   |GCC 12.2.0                |
|Debian 13           |2028-06    |2030-06           |✓                         |✓ |✓                   |GCC 14.2.0                |
|Debian Testing      |N/A        |                  |✓                         |  |✓                   |GCC 10.2.1                |
|Fedora 41           |2025-11-19 |                  |✓                         |✓ |✓                   |GCC 14.2.1                |
|Fedora 42           |2026-05-15 |                  |✓                         |✓ |✓                   |GCC 15.1.1                |
|openSUSE Leap 15.5  |2024-12-31 |                  |✓ [(*)](#sle--opensuse)   |✓ |✓                   |GCC 12.2.1                |
|openSUSE Leap 15.6  |2024-12-31 |                  |✓ [(*)](#sle--opensuse)   |✓ |✓                   |GCC 12.2.1                |
|openSUSE Tumbleweed |N/A        |                  |✓                         |✓ |✓                   |GCC 13.3.1                |
|Ubuntu 22.04        |2027-04-30 |                  |✓                         |✓ |✓                   |GCC 11.2.0                |
|Ubuntu 24.04        |2029-04-30 |                  |✓                         |✓ |✓                   |GCC 13.2.0 (+Clang 18.1.3)|
|Ubuntu 25.04        |2026-01-31 |                  |✓                         |✓ |✓                   |GCC 14.2.0                |
|macOS 14            |TBA        |                  |✓                         |✓ |                    |AppleClang 15.0.0         |
|macOS 15            |TBA        |                  |✓                         |✓ |                    |AppleClang 17.0.0         |
|FreeBSD 13.4        |2026-01-31 |                  |✓                         |✓ |                    |Clang 18.1.6              |
|FreeBSD 14.2        |2028-11-30 |                  |✓                         |✓ |                    |Clang 18.1.6              |

Notes
=====

Alpine
------

We run Alpine with musl libc in our CI and ensure it passes our regular testsuites. We're not currently including it among our supported platforms because we're not testing it as broadly as its use of musl warrants. We currently don't provide packages for Alpine.

Red Hat based systems
---------------------

Due to the build system we use to create binary packages (OBS), we can currently not provide binary packages for most RedHat based or derived distributions.
Fedora is the only such distribution for which we can currently provide binaries.

Source builds should continue to work on Red Hat derived distributions; please see the above matrix for the automated CI tests that we perform.

SLE & OpenSUSE
--------------

The default compiler is too old to compile recent versions of Zeek. Using the gcc-10 or gcc-11 packages allows compilation of Zeek. Similarly the default python installation is too old for recent versions of Zeek. Using the python39 packages works.