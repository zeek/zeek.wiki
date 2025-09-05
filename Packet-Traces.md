When experimenting with Zeek it is often very useful to work offline from trace files (PCAPs). Unfortunately (though not surprisingly) there aren't many public traces of significant volume. This page collects some, but please keep in mind that there's no such thing as "typical" network traffic.

* [chrissanders/packets repo](https://github.com/chrissanders/packets)
* [gymgit/s7-pcaps repo](https://github.com/gymgit/s7-pcaps) (S7 traffic)
* [malware-traffic/indicators repo](https://github.com/malware-traffic/indicators)
* [Malware Traffic Analysis](https://malware-traffic-analysis.net)
* [markofu/pcaps repo](https://github.com/markofu/pcaps) (around 2012)
* [NETRESEC PCAP archive](https://www.netresec.com/?page=PcapFiles) (around 2010-2015)
* [Packet Safari](https://app.packetsafari.com/pcaps/public)
* [Stratosphere's CTU-SME-11 dataset](https://zenodo.org/records/7958259)
* [Tshark pcap table](https://tshark.dev/search/pcaptable/)
* [University of Magdeburg pcap index](https://gitti.cs.uni-magdeburg.de/klamshoeft/ics-datasets/) (ICS, Malcolm, Modbus)
* [Wireshark's sample captures](https://wiki.wireshark.org/samplecaptures) (best for small, specific samples)
* [WRCCDC archive](https://archive.wrccdc.org/)

Zeek uses _external testsuites_ for testing on larger traffic samples that don't reside in Zeek's source tree, see for example our [zeek-testing repo](https://github.com/zeek/zeek-testing/).

Targeted searching on Google, Github, etc can be helpful, too. If you cannot find what you're looking for, don't hesitate to ask on the [Zeek Slack](https://zeek.org/slack) or [Discourse](https://community.zeek.org/) — our members will often be able to help.
