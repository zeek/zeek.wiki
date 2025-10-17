This is a non-exhaustive list of protocols that the team things would make good candidates for protocol analyzers.

### Router Advertisement

- [LLDP](https://en.wikipedia.org/wiki/Link_Layer_Discovery_Protocol)
- [CDP](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/cdp/configuration/15-mt/cdp-15-mt-book/nm-cdp-discover.html)
- [LLTP](https://en.wikipedia.org/wiki/Link_Layer_Topology_Discovery)

### IP Transports

- [SCTP](https://datatracker.ietf.org/doc/html/rfc9260)
- ~~[IGMP](https://datatracker.ietf.org/doc/html/rfc3376)~~ (see https://github.com/zeek-plugins/igmp)
- Various IPSec transport protocols (ESP, etc)

### Modern HTTP and related

- [SSE](https://html.spec.whatwg.org/multipage/server-sent-events.html#server-sent-events)
- [JSON-RPC](https://www.jsonrpc.org/specification)

### Home networking

- UPnP
- [NAT-PMP](https://en.wikipedia.org/wiki/NAT_Port_Mapping_Protocol)
- [PCP](https://en.wikipedia.org/wiki/NAT_Port_Mapping_Protocol)

### Supported by Kubeshark

- [AMQP](https://www.rabbitmq.com/amqp-0-9-1-reference)
- [Apache Kafka](https://kafka.apache.org/protocol)
- [Redis](https://redis.io/docs/latest/develop/reference/protocol-spec/)
- [GraphQL over HTTP 1/2](https://graphql.org/learn/serving-over-http/)

### Others

- [RTP](https://www.rfc-editor.org/rfc/rfc3550) / [RTSP](https://www.rfc-editor.org/rfc/rfc2326)