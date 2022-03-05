## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=purevpn \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e SERVER_COUNTRIES=Netherlands qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=purevpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=purevpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_REGIONS`: Comma separated list of [regions](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Region | City | Hostname | TCP | UDP |
| --- | --- | --- | --- | --- | --- |
| Australia | New South Wales | Sydney | `au-sd2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Australia | New South Wales | Sydney | `au-sd2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Australia | Western Australia | Perth | `au2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Australia | Western Australia | Perth | `au2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Australia | Western Australia | Perth | `au2-pe-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Australia | Western Australia | Perth | `au2-pe-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Austria | Vienna | Vienna | `at2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Austria | Vienna | Vienna | `at2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Belgium | Flanders | Zaventem | `vleu-be2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Brazil | São Paulo | São Paulo | `br2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Brazil | São Paulo | São Paulo | `br2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Bulgaria | Sofia-Capital | Sofia | `vleu-be2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Canada | British Columbia | Vancouver | `cav2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Canada | British Columbia | Vancouver | `cav2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Canada | Ontario | Toronto | `ca2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Canada | Ontario | Toronto | `ca2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Czech Republic | Hlavní město Praha | Prague | `cz2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Czech Republic | Hlavní město Praha | Prague | `cz2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| France | Île-de-France | Paris | `fr2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| France | Île-de-France | Paris | `fr2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `de2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Germany | Hesse | Frankfurt am Main | `de2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Hong Kong | Central and Western | Hong Kong | `hk2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Hong Kong | Central and Western | Hong Kong | `hk2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Hong Kong | Central and Western | Hong Kong | `vlap-ph2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Hong Kong | Central and Western | Hong Kong | `vlap-ph2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Italy | Lombardy | Milan | `it2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Italy | Lombardy | Milan | `it2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Japan | Tokyo | Tokyo | `jp2-ovpn.pointtoserver.com` | ❌ | ✅ |
| Korea | Gangwon-do | Hongch’ŏn | `kr2-ovpn.pointtoserver.com` | ❌ | ✅ |
| Malaysia | Kuala Lumpur | Kuala Lumpur | `my2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Malaysia | Kuala Lumpur | Kuala Lumpur | `my2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Netherlands | North Holland | Amsterdam | `nl2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Netherlands | North Holland | Amsterdam | `nl2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Netherlands | North Holland | Amsterdam | `vlap-th2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Netherlands | North Holland | Amsterdam | `vlap-th2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Norway | Oslo | Oslo | `vleu-no2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Norway | Oslo | Oslo | `vleu-no2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Poland | Mazovia | Warsaw | `pl2-ovpn.pointtoserver.com` | ❌ | ✅ |
| Portugal | Lisbon | Lisbon | `Pt2-ovpn.pointtoserver.com` | ❌ | ✅ |
| Russian Federation | St.-Petersburg | Saint Petersburg | `ru2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Russian Federation | St.-Petersburg | Saint Petersburg | `ru2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Singapore | Singapore | Singapore | `sg2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Singapore | Singapore | Singapore | `sg2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| South Africa | Gauteng | Johannesburg | `za2-ovpn.pointtoserver.com` | ❌ | ✅ |
| Sweden | Stockholm | Stockholm | `se2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Sweden | Stockholm | Stockholm | `se2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Switzerland | Zurich | Zürich | `ch2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Switzerland | Zurich | Zürich | `ch2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| Taiwan | Taiwan | Taipei | `tw2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Taiwan | Taiwan | Taipei | `tw2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United Kingdom | England | London | `ukg2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United Kingdom | England | London | `ukl2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United Kingdom | England | Manchester | `ukg2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United Kingdom | England | Manchester | `ukl2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United Kingdom | England | Manchester | `ukm2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United Kingdom | England | Manchester | `ukm2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | California | Los Angeles | `usla2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | California | Los Angeles | `vlus-mx2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | California | Los Angeles | `vlus-mx2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | California | San Jose | `ussf2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Florida | Miami | `usfl2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Florida | Miami | `usfl2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Georgia | Cumming | `in2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | New Jersey | Piscataway | `usny2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | New York | New York City | `usnj2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `usnj2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | New York | New York City | `usny2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `ussf2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | New York | New York City | `uswdc2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | New York | New York City | `vlus-pa2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `vlus-pa2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Pennsylvania | Pittsburgh | `in2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Texas | Allen | `usga2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Texas | Allen | `usil2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Texas | Dallas | `ustx2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Texas | Dallas | `ustx2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Virginia | Centreville | `usva2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Virginia | Reston | `usva2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Washington | Seattle | `ussa2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Washington, D.C. | Washington | `us2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Washington, D.C. | Washington | `us2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Washington, D.C. | Washington | `usga2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Washington, D.C. | Washington | `usil2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Washington, D.C. | Washington | `usla2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Washington, D.C. | Washington | `usphx2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Washington, D.C. | Washington | `ussa2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Washington, D.C. | Washington | `usut2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| United States | Washington, D.C. | Washington | `usut2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
| United States | Washington, D.C. | Washington | `uswdc2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Vietnam | Hanoi | Hanoi | `vlap-vn2-ovpn-tcp.pointtoserver.com` | ✅ | ❌ |
| Vietnam | Hanoi | Hanoi | `vlap-vn2-ovpn-udp.pointtoserver.com` | ❌ | ✅ |
