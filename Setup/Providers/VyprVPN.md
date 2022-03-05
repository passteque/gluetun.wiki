## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=vyprvpn \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e SERVER_REGIONS=Netherlands qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=vyprvpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_REGIONS=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=vyprvpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_REGIONS`: Comma separated list of [regions](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## VPN server port forwarding

By default, VyprVPN does not forward any port.

You need to disable the NAT firewall in the Manage services section of your account at [account.vyprvpn.com](https://account.vyprvpn.com/) ([source](https://support.vyprvpn.com/hc/en-us/articles/360039668472-Does-VyprVPN-support-Port-Forwarding-)).

All the ports will then be forwarded to you, so it's like you are running alone on the VPN server.

Therefore, you only need to allow these ports through the gluetun firewall by setting the ports you need in `FIREWALL_VPN_INPUT_PORTS`.
For example `FIREWALL_VPN_INPUT_PORTS=8000,9000`.

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Region | Hostname | TCP | UDP |
| --- | --- | --- | --- |
| Algeria | `dz1.vyprvpn.com` | ❌ | ✅ |
| Argentina | `ar1.vyprvpn.com` | ❌ | ✅ |
| Australia Melbourne | `au2.vyprvpn.com` | ❌ | ✅ |
| Australia Perth | `au3.vyprvpn.com` | ❌ | ✅ |
| Australia Sydney | `au1.vyprvpn.com` | ❌ | ✅ |
| Austria | `at1.vyprvpn.com` | ❌ | ✅ |
| Bahrain | `bh1.vyprvpn.com` | ❌ | ✅ |
| Belgium | `be1.vyprvpn.com` | ❌ | ✅ |
| Brazil | `br1.vyprvpn.com` | ❌ | ✅ |
| Bulgaria | `bg1.vyprvpn.com` | ❌ | ✅ |
| Canada | `ca1.vyprvpn.com` | ❌ | ✅ |
| Columbia | `co1.vyprvpn.com` | ❌ | ✅ |
| Costa Rica | `cr1.vyprvpn.com` | ❌ | ✅ |
| Czech Republic | `cz1.vyprvpn.com` | ❌ | ✅ |
| Denmark | `dk1.vyprvpn.com` | ❌ | ✅ |
| Dubai | `ae1.vyprvpn.com` | ❌ | ✅ |
| Egypt | `eg1.vyprvpn.com` | ❌ | ✅ |
| El Salvador | `sv1.vyprvpn.com` | ❌ | ✅ |
| Finland | `fi1.vyprvpn.com` | ❌ | ✅ |
| France | `fr1.vyprvpn.com` | ❌ | ✅ |
| Germany | `de1.vyprvpn.com` | ❌ | ✅ |
| Greece | `gr1.vyprvpn.com` | ❌ | ✅ |
| Hong Kong | `hk1.vyprvpn.com` | ❌ | ✅ |
| Iceland | `is1.vyprvpn.com` | ❌ | ✅ |
| India | `in1.vyprvpn.com` | ❌ | ✅ |
| Indonesia | `id1.vyprvpn.com` | ❌ | ✅ |
| Ireland | `ie1.vyprvpn.com` | ❌ | ✅ |
| Israel | `il1.vyprvpn.com` | ❌ | ✅ |
| Italy | `it1.vyprvpn.com` | ❌ | ✅ |
| Japan | `jp1.vyprvpn.com` | ❌ | ✅ |
| Latvia | `lv1.vyprvpn.com` | ❌ | ✅ |
| Liechtenstein | `li1.vyprvpn.com` | ❌ | ✅ |
| Lithuania | `lt1.vyprvpn.com` | ❌ | ✅ |
| Luxembourg | `lu1.vyprvpn.com` | ❌ | ✅ |
| Macao | `mo1.vyprvpn.com` | ❌ | ✅ |
| Malaysia | `my1.vyprvpn.com` | ❌ | ✅ |
| Maldives | `mv1.vyprvpn.com` | ❌ | ✅ |
| Marshall Islands | `mh1.vyprvpn.com` | ❌ | ✅ |
| Mexico | `mx1.vyprvpn.com` | ❌ | ✅ |
| Netherlands | `eu1.vyprvpn.com` | ❌ | ✅ |
| New Zealand | `nz1.vyprvpn.com` | ❌ | ✅ |
| Norway | `no1.vyprvpn.com` | ❌ | ✅ |
| Pakistan | `pk1.vyprvpn.com` | ❌ | ✅ |
| Panama | `pa1.vyprvpn.com` | ❌ | ✅ |
| Philippines | `ph1.vyprvpn.com` | ❌ | ✅ |
| Poland | `pl1.vyprvpn.com` | ❌ | ✅ |
| Portugal | `pt1.vyprvpn.com` | ❌ | ✅ |
| Qatar | `qa1.vyprvpn.com` | ❌ | ✅ |
| Romania | `ro1.vyprvpn.com` | ❌ | ✅ |
| Russia | `ru1.vyprvpn.com` | ❌ | ✅ |
| Saudi Arabia | `sa1.vyprvpn.com` | ❌ | ✅ |
| Singapore | `sg1.vyprvpn.com` | ❌ | ✅ |
| Slovakia | `sk1.vyprvpn.com` | ❌ | ✅ |
| Slovenia | `si1.vyprvpn.com` | ❌ | ✅ |
| South Korea | `kr1.vyprvpn.com` | ❌ | ✅ |
| Spain | `es1.vyprvpn.com` | ❌ | ✅ |
| Sweden | `se1.vyprvpn.com` | ❌ | ✅ |
| Switzerland | `ch1.vyprvpn.com` | ❌ | ✅ |
| Taiwan | `tw1.vyprvpn.com` | ❌ | ✅ |
| Thailand | `th1.vyprvpn.com` | ❌ | ✅ |
| Turkey | `tr1.vyprvpn.com` | ❌ | ✅ |
| USA Austin | `us3.vyprvpn.com` | ❌ | ✅ |
| USA Chicago | `us6.vyprvpn.com` | ❌ | ✅ |
| USA Los Angeles | `us1.vyprvpn.com` | ❌ | ✅ |
| USA Miami | `us4.vyprvpn.com` | ❌ | ✅ |
| USA New York | `us5.vyprvpn.com` | ❌ | ✅ |
| USA San Francisco | `us7.vyprvpn.com` | ❌ | ✅ |
| USA Seattle | `us8.vyprvpn.com` | ❌ | ✅ |
| USA Washington DC | `us2.vyprvpn.com` | ❌ | ✅ |
| Ukraine | `ua1.vyprvpn.com` | ❌ | ✅ |
| United Kingdom | `uk1.vyprvpn.com` | ❌ | ✅ |
| Uruguay | `uy1.vyprvpn.com` | ❌ | ✅ |
| Vietnam | `vn1.vyprvpn.com` | ❌ | ✅ |
