## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=nordvpn \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e REGION=Netherlands qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPNSP=nordvpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - REGION=Netherlands
```

## Required environment variables

- `VPNSP=nordvpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `REGION`: Comma separated list of [regions](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)
- `SERVER_NAME`: Comma separated list of [server names](#Servers)
- `SERVER_NUMBER`: Comma separated list of [server numbers](#Servers). For example `251` for `Italy #251` |

## Servers

The list of servers for NordVPN is available in the [source code](https://github.com/qdm12/gluetun/blob/master/internal/storage/servers.json).

The table of servers cannot be put here unfortunately as there are too many servers and the Github markdown engine then fails.
