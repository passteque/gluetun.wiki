## TLDR

### Wireguard

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=airvpn \
  -e VPN_TYPE=wireguard \
  -e WIREGUARD_PRIVATE_KEY=yCbHtKAgJASnJs2S/aZsjag9Fy04csmR4qDUDkJgX2c= \
  -e WIREGUARD_PRESHARED_KEY=yCbHtKAgJASnJs2S/aZsjag9Fy04csmR4qDUDkJgX2c= \
  -e WIREGUARD_ADDRESSES=10.99.99.99/32,ff:ff:ff...:ff/128 \
  qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=airvpn
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=yCbHtKAgJASnJs2S/aZsjag9Fy04csmR4qDUDkJgX2c=
      - WIREGUARD_PRESHARED_KEY=yCbHtKAgJASnJs2S/aZsjag9Fy04csmR4qDUDkJgX2c= \
      - WIREGUARD_ADDRESSES=10.99.99.99/32,ff:ff:ff...:ff/128
      - SERVER_COUNTRIES=Netherlands
```

### OpenVPN

1. Follow the steps here: [Client key](OpenVPN-client-key)
1. Follow the steps here: [Client certificate](OpenVPN-client-certificate)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=airvpn \
  -v /yourpath:/gluetun \
  -e SERVER_COUNTRIES=Netherlands \
  qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=airvpn
      - SERVER_COUNTRIES=Netherlands
    volumes:
      - ./gluetun:/gluetun
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=airvpn`
- For Wireguard:
  - `VPN_TYPE=wireguard`
  - `WIREGUARD_PRIVATE_KEY`
  - `WIREGUARD_PRESHARED_KEY`
  - `WIREGUARD_ADDRESSES`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_REGIONS`: Comma separated list of [regions](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_NAMES`: Comma separated list of [server names](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

The list of servers for AirVPN is available in the [source code](https://github.com/qdm12/gluetun/blob/master/internal/storage/servers.json).

The table of servers cannot be put here unfortunately as there are too many servers and the Github markdown engine then fails.
