## TLDR

```sh
# OpenVPN
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=mullvad \
-e VPN_TYPE=openvpn -e OPENVPN_USER=1355131650462193 \
-e SERVER_CITIES=amsterdam qmcgaw/gluetun
```

```sh
# Wireguard
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=mullvad \
-e VPN_TYPE=wireguard \
-e WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU= \
-e WIREGUARD_ADDRESSES="10.64.222.21/32" \
-e SERVER_CITIES=amsterdam qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=mullvad
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU=
      - WIREGUARD_ADDRESSES=10.64.222.21/32
      - SERVER_CITIES=Amsterdam
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=mullvad`

### OpenVPN only

- `OPENVPN_USER` which is your Mullvad user ID.

### Wireguard only

- `WIREGUARD_PRIVATE_KEY` is your 32 bytes key in base64 format. Note this is the same for all servers.
💁 [How to obtain it?](https://github.com/qdm12/gluetun/discussions/805#discussioncomment-2026642)
- `WIREGUARD_ADDRESSES` is your IP network interface address in the format `xx.xx.xx.xx/xx`.
Note this is specific by Wireguard keypair and the same for all servers.

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)
- `ISP`: Comma separated list of [ISPs](#Servers)
- `OWNED_ONLY`: If the VPN server is owned by Mullvad. It defaults to `no`, meaning it includes all servers. It can be set to `yes`.
- `VPN_ENDPOINT_PORT`: Custom OpenVPN server endpoint port to use
  - For TCP: `80`, `443` or `1401`
  - For UDP: `53`, `1194`, `1195`, `1196`, `1197`, `1300`, `1301`, `1302`, `1303` or `1400`
  - It defaults to `443` for TCP and `1194` for UDP
- `VPN_ENDPOINT_PORT`: Custom Wireguard server endpoint port to use

## VPN Port forwarding

1. Log in your Mullvad account at [https://mullvad.net/en/account](https://mullvad.net/en/account)
1. Obtain a port from [https://mullvad.net/en/account/#/ports](https://mullvad.net/en/account/#/ports)
1. Add the port to the environment variable `FIREWALL_VPN_INPUT_PORTS`

## IPv6 tunneling with OpenVPN

By default, IPv6 is just blocked by the firewall in gluetun.

If you want to tunnel IPv6 with Mullvad using OpenVPN:

1. Ensure your Kernel has IPv6

    ```sh
    lsmod | grep ipv6
    ```

    Should show something.
1. Set the environment variable `OPENVPN_IPV6` to `on`
1. Enable IPv6 in Docker for this container:
    - For a Docker run command, add the flag `--sysctl net.ipv6.conf.all.disable_ipv6=0` (or `--sysctl net.ipv6.conf.all.disable=0` on some systems)
    - For docker-compose.yml files, add this to your `gluetun` config block:

        ```yml
            sysctls:
              - net.ipv6.conf.all.disable_ipv6=0
        ```

1. Start the container

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

See [this page](Mullvad-servers) (⚠️ it loads slowly).
