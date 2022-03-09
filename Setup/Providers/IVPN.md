## TLDR

```sh
# OpenVPN
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=ivpn \
-e VPN_TYPE=openvpn -e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e SERVER_CITIES=amsterdam qmcgaw/gluetun
```

```sh
# Wireguard
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=ivpn \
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
      - VPN_SERVICE_PROVIDER=ivpn
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU=
      - WIREGUARD_ADDRESSES=10.64.222.21/32
      - SERVER_CITIES=Amsterdam
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=ivpn`

### OpenVPN only

- `OPENVPN_USER` can be your email address or your account ID (`i-xxxx-xxxx-xxxx` or `ivpn-xxxx-xxxx-xxxx`)
- `OPENVPN_PASSWORD` is needed if `OPENVPN_USER` is **not** your account ID.

### Wireguard only

- `WIREGUARD_PRIVATE_KEY` is your 32 bytes key in base64 format. Note this is specific by user and the same for all servers.
- `WIREGUARD_ADDRESSES` is your IP network interface address in the format `xx.xx.xx.xx/xx`. Note this is specific by user and the same for all servers.

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)
- `ISP`: Comma separated list of [ISPs](#Servers)
- `VPN_ENDPOINT_PORT`: Custom Wireguard server endpoint port to use, which can be one of: `2049`, `2050`, `53`, `30587`, `41893`, `48574`, `58237`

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

| Country | City | ISP | Hostname | VPN | TCP | UDP |
| --- | --- | --- | --- | --- | --- | --- |
| Australia | Sydney | M247 | `au-nsw1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Austria | Vienna | M247 | `at1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Belgium | Brussels | M247 | `be1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Brazil | Franca | Qnax | `br1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Bulgaria | Sofia | M247 | `bg1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Canada | Montreal | M247 | `ca-qc1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Canada | Montreal | M247 | `ca1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| Canada | Toronto | Amanah | `ca1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Canada | Toronto | Amanah | `ca2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Czech Republic | Prague | Datapacket | `cz1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Denmark | Copenhagen | M247 | `dk1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Finland | Helsinki | Creanova | `fi1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| France | Paris | Datapacket | `fr1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Germany | Frankfurt | Leaseweb | `de1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Germany | Frankfurt | Datapacket | `de1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| Germany | Frankfurt | Leaseweb | `de2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Hong Kong | Hong Kong | Leaseweb | `hk1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Hong Kong | Hong Kong | Leaseweb | `hk2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Hungary | Budapest | M247 | `hu1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Iceland | Reykjavik | Advania | `is1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Israel | Holon, Tel Aviv | HQServ | `il1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Italy | Milan | SEFlow | `it1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Italy | Milan | M247 | `it1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| Japan | Tokyo | M247 | `jp1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Luxembourg | Luxembourg | Evoluso | `lu1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Netherlands | Amsterdam | Datapacket | `nl1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| Netherlands | Amsterdam | Leaseweb | `nl3.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Netherlands | Amsterdam | Leaseweb | `nl4.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Netherlands | Amsterdam | Leaseweb | `nl5.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Netherlands | Amsterdam | Leaseweb | `nl6.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Netherlands | Amsterdam | Leaseweb | `nl7.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Netherlands | Amsterdam | Leaseweb | `nl8.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Norway | Oslo | Servethewrld | `no1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Poland | Warsaw | Datapacket | `pl1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Portugal | Lisbon | Hostwebis | `pt1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Romania | Bucharest | M247 | `ro1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Serbia | Belgrade | M247 | `rs1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Singapore | Singapore | M247 | `sg1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Singapore | Singapore | M247 | `sg1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| Slovakia | Bratislava | M247 | `sk1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Spain | Madrid | Datapacket | `es1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Sweden | Stockholm | GleSyS | `se1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Sweden | Stockholm | M247 | `se1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| Switzerland | Zurich | M247 | `ch1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Switzerland | Zurich | Privatelayer | `ch1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| Switzerland | Zurich | Privatelayer | `ch3.gw.ivpn.net` | openvpn | ✅ | ✅ |
| Ukraine | Kharkiv | Xservers | `ua1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United Kingdom | London | Datapacket | `gb1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United Kingdom | London | M247 | `gb1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| United Kingdom | London | Datapacket | `gb2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United Kingdom | Manchester | M247 | `gb-man1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Atlanta, GA | Quadranet | `us-ga1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Atlanta, GA | Datapacket | `us-ga1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| United States | Atlanta, GA | Quadranet | `us-ga2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Chicago, IL | Quadranet | `us-il1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Chicago, IL | Datapacket | `us-il1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| United States | Chicago, IL | Quadranet | `us-il2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Dallas, TX | Quadranet | `us-tx1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Dallas, TX | Quadranet | `us-tx1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| United States | Dallas, TX | Quadranet | `us-tx2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Las Vegas, NV | M247 | `us-nv1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Los Angeles, CA | Quadranet | `us-ca1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Los Angeles, CA | Datapacket | `us-ca1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| United States | Los Angeles, CA | Quadranet | `us-ca2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Los Angeles, CA | Leaseweb | `us-ca3.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Los Angeles, CA | Quadranet | `us-ca4.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Miami, FL | Quadranet | `us-fl1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | New Jersey, NJ | Quadranet | `us-nj3.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | New Jersey, NJ | M247 | `us-nj4.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | New York, NY | Leaseweb | `us-ny1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | New York, NY | M247 | `us-ny1.wg.ivpn.net` | wireguard | ❌ | ✅ |
| United States | New York, NY | Leaseweb | `us-ny2.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Phoenix, AZ | M247 | `us-az1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Salt Lake City, UT | 100TB | `us-ut1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Seattle, WA | Leaseweb | `us-wa1.gw.ivpn.net` | openvpn | ✅ | ✅ |
| United States | Washington, DC | Leaseweb | `us-dc1.gw.ivpn.net` | openvpn | ✅ | ✅ |
