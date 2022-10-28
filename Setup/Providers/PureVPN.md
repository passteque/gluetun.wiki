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
| Albania | Tirana | Tirana | `al2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Australia | New South Wales | Sydney | `ausd2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Australia | New South Wales | Sydney | `ausd2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Australia | New South Wales | The Entrance North | `nz2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Australia | New South Wales | The Entrance North | `nz2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Australia | Queensland | Brisbane | `au2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Australia | Victoria | Melbourne | `au2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Australia | Victoria | Melbourne | `aume2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Australia | Western Australia | Bunbury | `au2-pe-tcp.ptoserver.com` | ✅ | ❌ |
| Australia | Western Australia | Bunbury | `au2-pe-udp.ptoserver.com` | ❌ | ✅ |
| Austria | Lower Austria | Gerasdorf bei Wien | `at2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Austria | Lower Austria | Gerasdorf bei Wien | `at2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Belgium | Flanders | Zaventem | `be2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Brazil | São Paulo | São Paulo | `br2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Brazil | São Paulo | São Paulo | `br2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Bulgaria | Sofia-Capital | Sofia | `bg2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Bulgaria | Sofia-Capital | Sofia | `bg2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Canada | British Columbia | Vancouver | `cav2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Canada | British Columbia | Vancouver | `cav2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Canada | Ontario | Ottawa | `vg2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Canada | Ontario | Ottawa | `vg2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Canada | Quebec | Montréal | `ca2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Canada | Quebec | Montréal | `ca2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Canada | Quebec | Montréal | `caq2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Canada | Quebec | Montréal | `caq2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Costa Rica | San José | San José | `cr2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Czech Republic | Hlavní město Praha | Prague | `cz2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Denmark | Capital Region | Ballerup | `dk2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Egypt | Cairo | Cairo | `eg2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Egypt | Cairo | Cairo | `eg2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Estonia | Harjumaa | Tallinn | `ee2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Estonia | Harjumaa | Tallinn | `ee2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Finland | Uusimaa | Helsinki | `fi2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Finland | Uusimaa | Helsinki | `fi2-auto-udp.ptoserver.com` | ❌ | ✅ |
| France | Île-de-France | Paris | `fr2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| France | Île-de-France | Paris | `fr2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Georgia | T'bilisi | Tbilisi | `ge2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Georgia | T'bilisi | Tbilisi | `ge2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `af2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Germany | Hesse | Frankfurt am Main | `af2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `ao2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Germany | Hesse | Frankfurt am Main | `ao2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `bb2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `bd2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Germany | Hesse | Frankfurt am Main | `bd2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `bh2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Germany | Hesse | Frankfurt am Main | `bh2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `bm2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Germany | Hesse | Frankfurt am Main | `bm2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `bs2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Germany | Hesse | Frankfurt am Main | `bs2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `de2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Germany | Hesse | Frankfurt am Main | `dz2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Hong Kong | Central and Western | Hong Kong | `hk2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Hong Kong | Central and Western | Hong Kong | `hk2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Hungary | Budapest | Budapest | `hu2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| India | Maharashtra | Mumbai | `in2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| India | Maharashtra | Mumbai | `in2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Indonesia | Jakarta | Jakarta | `id2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Ireland | Leinster | Dublin | `ie2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Israel | Tel Aviv | Tel Aviv | `cy2-auto-tcp.ptoserver.com` | ✅ | ✅ |
| Italy | Lombardy | Milan | `it2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Italy | Lombardy | Milan | `it2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Japan | Tokyo | Tokyo | `jp2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Kenya | Nairobi Area | Nairobi | `ke2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Kenya | Nairobi Area | Nairobi | `ke2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Korea | Seoul | Yongsan-dong | `kr2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Latvia | Riga | Riga | `lv2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Latvia | Riga | Riga | `lv2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Lithuania | Kaunas | Kaunas | `lt2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Lithuania | Kaunas | Kaunas | `lt2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Luxembourg | Luxembourg | Luxembourg | `lu2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Luxembourg | Luxembourg | Luxembourg | `lu2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Malaysia | Kuala Lumpur | Kuala Lumpur | `my2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Moldova | Chișinău Municipality | Chisinau | `md2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Moldova | Chișinău Municipality | Chisinau | `md2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Monaco | Municipality of Monaco | Monaco | `mc2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Monaco | Municipality of Monaco | Monaco | `mc2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Netherlands | North Holland | Amsterdam | `om2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Netherlands | North Holland | Amsterdam | `pa2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Netherlands | North Holland | Amsterdam | `pa2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Netherlands | North Holland | Amsterdam | `pr2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Netherlands | North Holland | Amsterdam | `pr2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Nigeria | Lagos | Lagos | `ng2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Norway | Oslo | Oslo | `no2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Norway | Oslo | Oslo | `no2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Poland | Mazovia | Warsaw | `pl2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Romania | București | Bucharest | `ro2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Russian Federation | Moscow | Moscow | `ru2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Russian Federation | Moscow | Moscow | `ru2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Serbia | Central Serbia | Belgrade | `rs2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Serbia | Central Serbia | Belgrade | `rs2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Singapore | Singapore | Singapore | `bn2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Singapore | Singapore | Singapore | `ph2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Singapore | Singapore | Singapore | `sg2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Singapore | Singapore | Singapore | `sg2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Slovakia | Bratislavský Kraj | Bratislava | `sk2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Slovakia | Bratislavský Kraj | Bratislava | `sk2-auto-udp.ptoserver.com` | ❌ | ✅ |
| South Africa | Gauteng | Johannesburg | `za2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Switzerland | Zurich | Zürich | `ch2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Switzerland | Zurich | Zürich | `ch2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Taiwan | Taiwan | Taipei | `tw2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Taiwan | Taiwan | Taipei | `tw2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Thailand | Bangkok | Bangkok | `th2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Thailand | Bangkok | Bangkok | `th2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Ukraine | Kyiv City | Kyiv | `ua2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Ukraine | Kyiv City | Kyiv | `ua2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United Arab Emirates | Dubai | Dubai | `ae2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United Arab Emirates | Dubai | Dubai | `ae2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United Kingdom | England | London | `uk2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United Kingdom | England | London | `uk2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United Kingdom | England | London | `ukl2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United Kingdom | England | London | `ukm2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United Kingdom | England | Manchester | `ukm2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | California | Los Angeles | `usca2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | California | Los Angeles | `usca2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | California | Los Angeles | `usphx2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | California | Los Angeles | `usphx2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | California | San Francisco | `ussf2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Florida | Miami | `usfl2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Florida | Miami | `usfl2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | Georgia | Atlanta | `usga2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Georgia | Atlanta | `usga2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | Illinois | Chicago | `usil2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | Illinois | Evergreen Park | `cr2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `ar2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `ar2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | New York | New York City | `aw2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `bo2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `bo2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | New York | New York City | `usnj2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `usnj2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | New York | New York City | `usny2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | New York | New York City | `usny2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | Texas | Dallas | `ustx2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | Texas | Houston | `mx2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Texas | Houston | `ustx2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Utah | Salt Lake City | `usut2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Utah | Salt Lake City | `usut2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | Virginia | Herndon | `usva2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Virginia | Reston | `uswdc2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Virginia | Reston | `uswdc2-auto-udp.ptoserver.com` | ❌ | ✅ |
| United States | Washington | Seattle | `ussa2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| United States | Washington | Seattle | `ussa2-auto-udp.ptoserver.com` | ❌ | ✅ |
| Vietnam | Hanoi | Hanoi | `vn2-auto-tcp.ptoserver.com` | ✅ | ❌ |
| Vietnam | Hanoi | Hanoi | `vn2-auto-udp.ptoserver.com` | ❌ | ✅ |
