## Table of content

1. [What is all this Go code](#What-is-all-this-Go-code)
1. [What files does it download after tunneling](#What-files-does-it-download-after-tunneling)
1. [Healthcheck](#Healthcheck)

## What is all this Go code

The Go code was essentially a big rewrite of the previous shell entrypoint.
It now acts a supervisor program, and has a built-in HTTP control server.

It allows for:

- better testing
- better maintainability
- ease of implementing new features
- faster start time
- asynchronous/parallel operations
- Restarting openvpn/unbound when needed without quitting the container

It is mostly made of the [internal directory](../internal) and the entry Go file [cmd/main.go](../cmd/main.go).

## What files does it download after tunneling

If `DOT=off`, Unbound won't run and therefore no file will be downloaded by the program at all.

If `DOT=on`, after tunneling, it downloads at start (and periodically if `DNS_UPDATE_PERIOD` is not `0`):

- [DNS named root](https://github.com/qdm12/files/blob/master/named.root.updated) and the [DNS root key](https://github.com/qdm12/files/blob/master/root.key.updated) for Unbound
- If `BLOCK_MALICIOUS=on`: [Malicious hostnames and IP addresses block lists](https://github.com/qdm12/files) for Unbound
- If `BLOCK_SURVEILLANCE=on`: [Surveillance hostnames and IP addresses block lists](https://github.com/qdm12/files) for Unbound
- If `BLOCK_ADS=on`: [Ads hostnames and IP addresses block lists](https://github.com/qdm12/files) for Unbound

## Healthcheck

For Docker, docker-compose and Docker Swarm, there is a built-in [Docker healthcheck](https://docs.docker.com/engine/reference/builder/#healthcheck) running periodically which verifies DNS resolution of github.com is working, to ensure DNS over TLS **and** the Openvpn connection are both working.

If this is bothering you, you [can disable it](Advanced-setup#Disable-the-healthcheck).
