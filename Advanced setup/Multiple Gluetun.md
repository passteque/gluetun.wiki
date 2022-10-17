## Multiple Gluetun

You can easily run multiple Gluetun containers on the same host machine without any conflict.

On the other hand, there are few tricks to lower resource usage.

### Common DNS server

You can run a shared DNS server for all your Gluetun instances, there are two possible options

#### Non VPN DNS server

You can have a DNS server such as [`qmcgaw/dns:v2.0.0-beta`](https://github.com/qdm12/dns/tree/v2.0.0-beta) and assign it a fixed IP address.

- it will have to tunnel through a single Gluetun, or not tunnel at all


Distribute the cache?