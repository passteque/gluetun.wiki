## TLDR

```sh
# OpenVPN
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=ivpn \
-e VPN_TYPE=openvpn -e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e CITY=amsterdam qmcgaw/gluetun
```

```sh
# Wireguard
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=ivpn \
-e VPN_TYPE=wireguard \
-e WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU= \
-e WIREGUARD_ADDRESS="10.64.222.21/32" \
-e CITY=amsterdam qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPNSP=ivpn
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU=
      - WIREGUARD_ADDRESS=10.64.222.21/32
      - CITY=Amsterdam
```

## Required environment variables

- `VPNSP=ivpn`

### OpenVPN only

- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

### Wireguard only

- `WIREGUARD_PRIVATE_KEY` is your 32 bytes key in base64 format. Note this is specific by user and the same for all servers.
- `WIREGUARD_ADDRESS` is your IP network interface address in the format `xx.xx.xx.xx/xx`. Note this is specific by user and the same for all servers.

## Optional environment variables

- `COUNTRY`: Comma separated list of [countries](#Servers)
- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)
- `ISP`: Comma separated list of [ISPs](#Servers)
- `WIREGUARD_ENDPOINT_PORT`: Custom Wireguard server endpoint port to use, which can be one of: `2049`, `2050`, `53`, `30587`, `41893`, `48574`, `58237`

## VPN Port forwarding

1. Log in your Mullvad account at [https://ivpn.net/en/account](https://ivpn.net/en/account)
1. Obtain a port from [https://ivpn.net/en/account/#/ports](https://ivpn.net/en/account/#/ports)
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

| Country | City | Hostname |
| --- | --- | --- |
| Australia |  | `au-nsw.gw.ivpn.net` |
| Austria |  | `at.gw.ivpn.net` |
| Belgium |  | `be.gw.ivpn.net` |
| Brazil |  | `br.gw.ivpn.net` |
| Canada | Montreal | `ca-qc.gw.ivpn.net` |
| Canada | Toronto | `ca.gw.ivpn.net` |
| Czech Republic |  | `cz.gw.ivpn.net` |
| Denmark |  | `dk.gw.ivpn.net` |
| Finland |  | `fi.gw.ivpn.net` |
| France |  | `fr.gw.ivpn.net` |
| Germany |  | `de.gw.ivpn.net` |
| Hong Kong |  | `hk.gw.ivpn.net` |
| Hungary |  | `hu.gw.ivpn.net` |
| Iceland |  | `is.gw.ivpn.net` |
| Israel |  | `il.gw.ivpn.net` |
| Italy |  | `it.gw.ivpn.net` |
| Japan |  | `jp.gw.ivpn.net` |
| Luxembourg |  | `lu.gw.ivpn.net` |
| Netherlands |  | `nl.gw.ivpn.net` |
| Norway |  | `no.gw.ivpn.net` |
| Poland |  | `pl.gw.ivpn.net` |
| Portugal |  | `pt.gw.ivpn.net` |
| Romania |  | `ro.gw.ivpn.net` |
| Serbia |  | `rs.gw.ivpn.net` |
| Singapore |  | `sg.gw.ivpn.net` |
| Slovakia |  | `sk.gw.ivpn.net` |
| Sweden |  | `se.gw.ivpn.net` |
| Switzerland |  | `ch.gw.ivpn.net` |
| USA | Atlanta | `us-ga.gw.ivpn.net` |
| USA | Chicago | `us-il.gw.ivpn.net` |
| USA | Dallas | `us-tx.gw.ivpn.net` |
| USA | Las Vegas | `us-nv.gw.ivpn.net` |
| USA | Los Angeles | `us-ca.gw.ivpn.net` |
| USA | Miami | `us-fl.gw.ivpn.net` |
| USA | New Jersey | `us-nj.gw.ivpn.net` |
| USA | New York | `us-ny.gw.ivpn.net` |
| USA | Phoenix | `us-az.gw.ivpn.net` |
| USA | Salt Lake City | `us-ut.gw.ivpn.net` |
| USA | Seattle | `us-wa.gw.ivpn.net` |
| USA | Washington | `us-dc.gw.ivpn.net` |
| Ukraine |  | `ua.gw.ivpn.net` |
| United Kingdom | London | `gb.gw.ivpn.net` |
| United Kingdom | Manchester | `gb-man.gw.ivpn.net` |
