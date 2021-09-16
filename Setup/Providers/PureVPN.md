## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=purevpn \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e COUNTRY=Netherlands qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPNSP=purevpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - COUNTRY=Netherlands
```

## Required environment variables

- `VPNSP=purevpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `COUNTRY`: Comma separated list of [countries](#Servers)
- `REGION`: Comma separated list of [regions](#Servers)
- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Region | City | Hostname | TCP | UDP |
| --- | --- | --- | --- | --- | --- |
| Australia | New South Wales | Sydney | `au-sd2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Australia | New South Wales | Sydney | `au-sd2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Australia | Western Australia | Perth | `au2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Australia | Western Australia | Perth | `au2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Australia | Western Australia | Perth | `au2-pe-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Australia | Western Australia | Perth | `au2-pe-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Austria | Vienna | Vienna | `at2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Austria | Vienna | Vienna | `at2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Belgium | Flanders | Zaventem | `vleu-be2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Belgium | Flanders | Zaventem | `vleu-be2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Brazil | São Paulo | São Paulo | `br2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Brazil | São Paulo | São Paulo | `br2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Canada | British Columbia | Vancouver | `cav2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Canada | British Columbia | Vancouver | `cav2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Canada | Ontario | Toronto | `ca2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Canada | Ontario | Toronto | `ca2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Czech Republic | Hlavní město Praha | Prague | `cz2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Czech Republic | Hlavní město Praha | Prague | `cz2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| France | Île-de-France | Paris | `fr2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| France | Île-de-France | Paris | `fr2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Germany | Hesse | Frankfurt am Main | `de2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Germany | Hesse | Frankfurt am Main | `de2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Hong Kong | Central and Western | Hong Kong | `hk2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Hong Kong | Central and Western | Hong Kong | `hk2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Hong Kong | Central and Western | Hong Kong | `vlap-ph2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Hong Kong | Central and Western | Hong Kong | `vlap-ph2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| India | Tamil Nadu | Tinnanūr | `in2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Indonesia | Aceh | Bireun | `in2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Italy | Lombardy | Milan | `it2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Italy | Lombardy | Milan | `it2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Japan | Okinawa | Hirara | `tw2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Japan | Okinawa | Hirara | `tw2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Japan | Tokyo | Tokyo | `jp2-ovpn.pointtoserver.com` | [ ] | [x] |
| Korea | Seoul | Seoul | `kr2-ovpn.pointtoserver.com` | [ ] | [x] |
| Malaysia | Kuala Lumpur | Kuala Lumpur | `my2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Malaysia | Kuala Lumpur | Kuala Lumpur | `my2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Netherlands | North Holland | Amsterdam | `nl2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Netherlands | North Holland | Amsterdam | `nl2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Netherlands | North Holland | Amsterdam | `vlap-th2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Netherlands | North Holland | Amsterdam | `vlap-th2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Norway | Oslo | Oslo | `vleu-no2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Norway | Oslo | Oslo | `vleu-no2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Poland | Mazovia | Warsaw | `pl2-ovpn.pointtoserver.com` | [ ] | [x] |
| Portugal | Lisbon | Lisbon | `Pt2-ovpn.pointtoserver.com` | [ ] | [x] |
| Russian Federation | St.-Petersburg | Saint Petersburg | `ru2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Russian Federation | St.-Petersburg | Saint Petersburg | `ru2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Singapore | Singapore | Singapore | `sg2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Singapore | Singapore | Singapore | `sg2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Singapore | Singapore | Singapore | `vlap-vn2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Singapore | Singapore | Singapore | `vlap-vn2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| South Africa | Gauteng | Johannesburg | `za2-ovpn.pointtoserver.com` | [ ] | [x] |
| Sweden | Stockholm | Stockholm | `se2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Sweden | Stockholm | Stockholm | `se2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| Switzerland | Zurich | Zürich | `ch2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| Switzerland | Zurich | Zürich | `ch2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United Kingdom | England | London | `ukg2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United Kingdom | England | London | `ukg2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United Kingdom | England | London | `ukl2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United Kingdom | England | London | `ukl2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United Kingdom | England | Manchester | `ukm2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | California | Los Angeles | `usla2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | California | Los Angeles | `vlus-mx2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | California | Los Angeles | `vlus-mx2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | California | Milpitas | `usphx2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | California | Milpitas | `ussf2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | California | Milpitas | `ussf2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Florida | Miami | `usfl2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | Florida | Miami | `usfl2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | New Jersey | Harrison | `vlus-pa2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | New Jersey | Harrison | `vlus-pa2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | New York | New York City | `usnj2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | New York | New York City | `usnj2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | New York | New York City | `usny2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | New York | New York City | `usny2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Texas | Allen | `usga2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | Texas | Allen | `usil2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | Texas | Dallas | `ukm2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Texas | Dallas | `ussa2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Texas | Dallas | `ustx2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | Texas | Dallas | `ustx2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Utah | Salt Lake City | `us2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Utah | Salt Lake City | `usga2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Utah | Salt Lake City | `usil2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Utah | Salt Lake City | `usla2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Utah | Salt Lake City | `usut2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Utah | Salt Lake City | `uswdc2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Virginia | Reston | `usva2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | Virginia | Reston | `usva2-ovpn-udp.pointtoserver.com` | [ ] | [x] |
| United States | Washington, D.C. | Washington | `us2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | Washington, D.C. | Washington | `ussa2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | Washington, D.C. | Washington | `usut2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
| United States | Washington, D.C. | Washington | `uswdc2-ovpn-tcp.pointtoserver.com` | [x] | [ ] |
