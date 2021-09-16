## TLDR

💁 To use with Wireguard, see [Wireguard#Custom-setup](Wireguard#Custom-setup).

1. Follow the steps here: [Client key](Client-key)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=wevpn \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e CITY=Amsterdam qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPNSP=wevpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - CITY=Amsterdam
```

## Required environment variables

- `VPNSP=wevpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)
- `OPENVPN_PORT`: Custom OpenVPN server endpoint port
  - For TCP: `53`, `1195`, `1199` or `2018`
  - For UDP: `80`, `1194` or `1198`

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

TODO
