## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=privado \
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
      - VPN_SERVICE_PROVIDER=privado
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=privado`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_REGIONS`: Comma separated list of [regions](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Region | City | Hostname |
| --- | --- | --- | --- |
| Argentina | Buenos Aires F.D. | Buenos Aires | `eze-001.vpn.privado.io` |
| Australia | New South Wales | Sydney | `syd-001.vpn.privado.io` |
| Australia | New South Wales | Sydney | `syd-002.vpn.privado.io` |
| Australia | New South Wales | Sydney | `syd-003.vpn.privado.io` |
| Australia | New South Wales | Sydney | `syd-004.vpn.privado.io` |
| Austria | Vienna | Vienna | `vie-001.vpn.privado.io` |
| Austria | Vienna | Vienna | `vie-002.vpn.privado.io` |
| Austria | Vienna | Vienna | `vie-003.vpn.privado.io` |
| Austria | Vienna | Vienna | `vie-004.vpn.privado.io` |
| Belgium | Flanders | Zaventem | `bru-001.vpn.privado.io` |
| Belgium | Flanders | Zaventem | `bru-002.vpn.privado.io` |
| Belgium | Flanders | Zaventem | `bru-003.vpn.privado.io` |
| Belgium | Flanders | Zaventem | `bru-004.vpn.privado.io` |
| Brazil | São Paulo | São Paulo | `gru-001.vpn.privado.io` |
| Brazil | São Paulo | São Paulo | `gru-002.vpn.privado.io` |
| Bulgaria | Sofia-Capital | Sofia | `sof-001.vpn.privado.io` |
| Bulgaria | Sofia-Capital | Sofia | `sof-002.vpn.privado.io` |
| Canada | British Columbia | Vancouver | `yvr-001.vpn.privado.io` |
| Canada | British Columbia | Vancouver | `yvr-002.vpn.privado.io` |
| Canada | Ontario | Toronto | `yyz-003.vpn.privado.io` |
| Canada | Quebec | Montréal | `yul-001.vpn.privado.io` |
| Canada | Quebec | Montréal | `yul-002.vpn.privado.io` |
| Canada | Quebec | Montréal | `yul-004.vpn.privado.io` |
| Czech Republic | Hlavní město Praha | Prague | `prg-002.vpn.privado.io` |
| Denmark | Capital Region | Copenhagen | `cph-001.vpn.privado.io` |
| Denmark | Capital Region | Copenhagen | `cph-002.vpn.privado.io` |
| Denmark | Capital Region | Copenhagen | `cph-003.vpn.privado.io` |
| Denmark | Capital Region | Copenhagen | `cph-004.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-005.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-006.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-007.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-008.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-009.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-010.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-013.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-015.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-016.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-017.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-018.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-020.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-023.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-025.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-026.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-027.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-028.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-029.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-030.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-031.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-032.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-033.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-034.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-035.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-037.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-039.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-041.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-042.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-043.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-044.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-046.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-047.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-048.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-049.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-051.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-053.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-054.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-056.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-057.vpn.privado.io` |
| France | Hauts-de-France | Roubaix | `waw-058.vpn.privado.io` |
| France | Île-de-France | Paris | `cdg-001.vpn.privado.io` |
| France | Île-de-France | Paris | `cdg-002.vpn.privado.io` |
| France | Île-de-France | Paris | `cdg-003.vpn.privado.io` |
| France | Île-de-France | Paris | `cdg-004.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `ber-001.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `fra-001.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `fra-002.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `fra-003.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `fra-004.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `fra-005.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `fra-006.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `fra-007.vpn.privado.io` |
| Germany | Hesse | Frankfurt am Main | `fra-008.vpn.privado.io` |
| Greece | Attica | Athens | `ath-001.vpn.privado.io` |
| Greece | Attica | Athens | `ath-002.vpn.privado.io` |
| Greece | Attica | Athens | `ath-003.vpn.privado.io` |
| Greece | Attica | Athens | `ath-004.vpn.privado.io` |
| Hong Kong | Central and Western | Hong Kong | `hkg-001.vpn.privado.io` |
| Hong Kong | Central and Western | Hong Kong | `hkg-003.vpn.privado.io` |
| Hong Kong | Central and Western | Hong Kong | `hkg-004.vpn.privado.io` |
| Hungary | Budapest | Budapest | `bud-001.vpn.privado.io` |
| Hungary | Budapest | Budapest | `bud-002.vpn.privado.io` |
| Iceland | Capital Region | Reykjavík | `rkv-001.vpn.privado.io` |
| Iceland | Capital Region | Reykjavík | `rkv-002.vpn.privado.io` |
| India | Maharashtra | Mumbai | `bom-001.vpn.privado.io` |
| India | Maharashtra | Mumbai | `bom-002.vpn.privado.io` |
| Ireland | Leinster | Dublin | `dub-001.vpn.privado.io` |
| Ireland | Leinster | Dublin | `dub-002.vpn.privado.io` |
| Ireland | Leinster | Dublin | `dub-003.vpn.privado.io` |
| Ireland | Leinster | Dublin | `dub-004.vpn.privado.io` |
| Israel | Tel Aviv | Tel Aviv | `jrs-001.vpn.privado.io` |
| Israel | Tel Aviv | Tel Aviv | `jrs-002.vpn.privado.io` |
| Italy | Lombardy | Figino | `mxp-001.vpn.privado.io` |
| Italy | Lombardy | Figino | `mxp-002.vpn.privado.io` |
| Japan | Tokyo | Tokyo | `nrt-001.vpn.privado.io` |
| Japan | Tokyo | Tokyo | `nrt-002.vpn.privado.io` |
| Japan | Tokyo | Tokyo | `nrt-003.vpn.privado.io` |
| Korea | Seoul | Seoul | `icn-001.vpn.privado.io` |
| Korea | Seoul | Seoul | `icn-002.vpn.privado.io` |
| Latvia | Riga | Riga | `rix-001.vpn.privado.io` |
| Latvia | Riga | Riga | `rix-002.vpn.privado.io` |
| Lithuania | Marijampolė County | Marijampolė | `vno-001.vpn.privado.io` |
| Lithuania | Vilnius | Vilnius | `vno-002.vpn.privado.io` |
| Netherlands | North Holland | Amsterdam | `ams-009.vpn.privado.io` |
| Netherlands | North Holland | Amsterdam | `ams-010.vpn.privado.io` |
| Netherlands | North Holland | Amsterdam | `ams-011.vpn.privado.io` |
| Netherlands | North Holland | Amsterdam | `ams-012.vpn.privado.io` |
| Netherlands | North Holland | Amsterdam | `ams-013.vpn.privado.io` |
| Netherlands | North Holland | Amsterdam | `ams-014.vpn.privado.io` |
| Netherlands | North Holland | Amsterdam | `ams-015.vpn.privado.io` |
| Netherlands | North Holland | Amsterdam | `ams-016.vpn.privado.io` |
| New Zealand | Auckland | Auckland | `akl-004.vpn.privado.io` |
| New Zealand | Auckland | Auckland | `akl-005.vpn.privado.io` |
| Norway | Oslo | Oslo | `osl-001.vpn.privado.io` |
| Norway | Oslo | Oslo | `osl-002.vpn.privado.io` |
| Poland | Mazovia | Warsaw | `waw-001.vpn.privado.io` |
| Poland | Mazovia | Warsaw | `waw-002.vpn.privado.io` |
| Poland | Mazovia | Warsaw | `waw-003.vpn.privado.io` |
| Poland | Mazovia | Warsaw | `waw-004.vpn.privado.io` |
| Portugal | Lisbon | Lisbon | `lis-001.vpn.privado.io` |
| Portugal | Lisbon | Lisbon | `lis-002.vpn.privado.io` |
| Romania | Bucureşti | Bucharest | `otp-001.vpn.privado.io` |
| Romania | Bucureşti | Bucharest | `otp-002.vpn.privado.io` |
| Serbia | Central Serbia | Belgrade | `beg-001.vpn.privado.io` |
| Serbia | Central Serbia | Belgrade | `beg-002.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-002.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-003.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-004.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-005.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-006.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-007.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-009.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-010.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-012.vpn.privado.io` |
| Singapore | Singapore | Singapore | `kul-013.vpn.privado.io` |
| Singapore | Singapore | Singapore | `sin-001.vpn.privado.io` |
| Singapore | Singapore | Singapore | `sin-002.vpn.privado.io` |
| Singapore | Singapore | Singapore | `sin-003.vpn.privado.io` |
| Singapore | Singapore | Singapore | `sin-004.vpn.privado.io` |
| Slovakia | Bratislavský Kraj | Bratislava | `bts-001.vpn.privado.io` |
| South Africa | Gauteng | Johannesburg | `jnb-001.vpn.privado.io` |
| South Africa | Gauteng | Johannesburg | `jnb-002.vpn.privado.io` |
| Spain | Madrid | Madrid | `mad-001.vpn.privado.io` |
| Spain | Madrid | Madrid | `mad-002.vpn.privado.io` |
| Spain | Madrid | Madrid | `mad-003.vpn.privado.io` |
| Spain | Madrid | Madrid | `mad-004.vpn.privado.io` |
| Sweden | Stockholm | Stockholm | `arn-001.vpn.privado.io` |
| Sweden | Stockholm | Stockholm | `arn-002.vpn.privado.io` |
| Sweden | Stockholm | Stockholm | `arn-003.vpn.privado.io` |
| Sweden | Stockholm | Stockholm | `arn-004.vpn.privado.io` |
| Switzerland | Zurich | Zürich | `zrh-002.vpn.privado.io` |
| Switzerland | Zurich | Zürich | `zrh-003.vpn.privado.io` |
| Switzerland | Zurich | Zürich | `zrh-004.vpn.privado.io` |
| Thailand | Bangkok | Bangkok | `bkk-001.vpn.privado.io` |
| Thailand | Bangkok | Bangkok | `bkk-002.vpn.privado.io` |
| Turkey | Istanbul | Istanbul | `ist-001.vpn.privado.io` |
| Turkey | Istanbul | Istanbul | `ist-002.vpn.privado.io` |
| Ukraine | Kyiv City | Kyiv | `iev-001.vpn.privado.io` |
| Ukraine | Kyiv City | Kyiv | `iev-002.vpn.privado.io` |
| United Kingdom | England | London | `lhr-001.vpn.privado.io` |
| United Kingdom | England | London | `lhr-002.vpn.privado.io` |
| United Kingdom | England | London | `lhr-003.vpn.privado.io` |
| United Kingdom | England | London | `lhr-004.vpn.privado.io` |
| United Kingdom | England | Manchester | `man-001.vpn.privado.io` |
| United Kingdom | England | Manchester | `man-002.vpn.privado.io` |
| United Kingdom | England | Manchester | `man-003.vpn.privado.io` |
| United Kingdom | England | Manchester | `man-004.vpn.privado.io` |
| United States | California | Los Angeles | `lax-001.vpn.privado.io` |
| United States | California | Los Angeles | `lax-002.vpn.privado.io` |
| United States | California | Los Angeles | `lax-003.vpn.privado.io` |
| United States | California | Los Angeles | `lax-004.vpn.privado.io` |
| United States | California | Los Angeles | `lax-005.vpn.privado.io` |
| United States | California | Los Angeles | `lax-006.vpn.privado.io` |
| United States | California | Los Angeles | `lax-007.vpn.privado.io` |
| United States | California | Los Angeles | `lax-008.vpn.privado.io` |
| United States | California | Los Angeles | `lax-010.vpn.privado.io` |
| United States | California | Los Angeles | `mex-003.vpn.privado.io` |
| United States | California | Los Angeles | `mex-004.vpn.privado.io` |
| United States | California | Los Angeles | `mex-005.vpn.privado.io` |
| United States | California | Los Angeles | `mex-006.vpn.privado.io` |
| United States | California | Los Angeles | `mex-007.vpn.privado.io` |
| United States | California | Los Angeles | `mex-008.vpn.privado.io` |
| United States | California | Los Angeles | `mex-009.vpn.privado.io` |
| United States | California | Santa Clara | `mex-001.vpn.privado.io` |
| United States | California | Santa Clara | `mex-002.vpn.privado.io` |
| United States | Florida | Miami | `mia-002.vpn.privado.io` |
| United States | Florida | Miami | `mia-003.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-007.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-011.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-012.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-014.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-015.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-016.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-017.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-018.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-019.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-020.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-021.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-022.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-024.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-025.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-026.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-027.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-028.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-029.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-030.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-031.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-032.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-033.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-034.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-046.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-048.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-049.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-050.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-052.vpn.privado.io` |
| United States | Illinois | Chicago | `ord-055.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-008.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-035.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-036.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-039.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-040.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-047.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-051.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-053.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-054.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-056.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-059.vpn.privado.io` |
| United States | Minnesota | Minnetonka | `ord-061.vpn.privado.io` |
| United States | Missouri | St. Louis | `stl-001.vpn.privado.io` |
| United States | Missouri | St. Louis | `stl-002.vpn.privado.io` |
| United States | New York | Buffalo | `ord-003.vpn.privado.io` |
| United States | New York | Buffalo | `ord-004.vpn.privado.io` |
| United States | New York | Buffalo | `ord-005.vpn.privado.io` |
| United States | New York | New York City | `jfk-002.vpn.privado.io` |
| United States | New York | New York City | `jfk-003.vpn.privado.io` |
| United States | New York | New York City | `jfk-005.vpn.privado.io` |
| United States | New York | New York City | `jfk-007.vpn.privado.io` |
| United States | New York | New York City | `jfk-008.vpn.privado.io` |
| United States | New York | New York City | `jfk-009.vpn.privado.io` |
| United States | New York | New York City | `jfk-010.vpn.privado.io` |
| United States | New York | New York City | `jfk-011.vpn.privado.io` |
| United States | New York | New York City | `jfk-012.vpn.privado.io` |
| United States | New York | New York City | `jfk-014.vpn.privado.io` |
| United States | New York | New York City | `jfk-015.vpn.privado.io` |
| United States | New York | New York City | `jfk-016.vpn.privado.io` |
| United States | New York | New York City | `jfk-017.vpn.privado.io` |
| United States | New York | New York City | `jfk-018.vpn.privado.io` |
| United States | New York | New York City | `jfk-019.vpn.privado.io` |
| United States | New York | New York City | `jfk-020.vpn.privado.io` |
| United States | New York | New York City | `jfk-021.vpn.privado.io` |
| United States | New York | New York City | `jfk-022.vpn.privado.io` |
| United States | New York | New York City | `jfk-023.vpn.privado.io` |
| United States | New York | New York City | `jfk-024.vpn.privado.io` |
| United States | New York | New York City | `jfk-025.vpn.privado.io` |
| United States | New York | New York City | `jfk-026.vpn.privado.io` |
| United States | New York | New York City | `jfk-027.vpn.privado.io` |
| United States | New York | New York City | `jfk-028.vpn.privado.io` |
| United States | New York | New York City | `jfk-029.vpn.privado.io` |
| United States | New York | New York City | `jfk-030.vpn.privado.io` |
| United States | New York | New York City | `jfk-032.vpn.privado.io` |
| United States | New York | New York City | `jfk-034.vpn.privado.io` |
| United States | New York | New York City | `jfk-035.vpn.privado.io` |
| United States | New York | New York City | `jfk-036.vpn.privado.io` |
| United States | North Carolina | Beaufort | `ord-038.vpn.privado.io` |
| United States | North Carolina | Beaufort | `ord-041.vpn.privado.io` |
| United States | North Carolina | Beaufort | `ord-042.vpn.privado.io` |
| United States | North Carolina | Beaufort | `ord-044.vpn.privado.io` |
| United States | North Carolina | Beaufort | `ord-057.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-001.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-002.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-003.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-004.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-006.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-007.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-008.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-009.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-010.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-011.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-012.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-013.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-014.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-015.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-016.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-017.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-018.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-019.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-020.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-021.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-022.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-023.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-024.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-025.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-026.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-027.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-028.vpn.privado.io` |
| United States | Oregon | Portland | `pdx-030.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-001.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-002.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-003.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-006.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-007.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-008.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-009.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-010.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-011.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-012.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-013.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-014.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-015.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-016.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-017.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-018.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-020.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-021.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-022.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-023.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-024.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-025.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-026.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-028.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-029.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-030.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-032.vpn.privado.io` |
| United States | Texas | Dallas | `dfw-033.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-003.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-004.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-005.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-006.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-007.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-008.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-009.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-011.vpn.privado.io` |
| United States | Virginia | Ashburn | `dca-012.vpn.privado.io` |
| United States | Washington | Mirrormont | `sea-003.vpn.privado.io` |
| United States | Washington | Mirrormont | `sea-004.vpn.privado.io` |
| United States | Washington | Seattle | `sea-001.vpn.privado.io` |
| United States | Washington | Seattle | `sea-002.vpn.privado.io` |
| United States | Washington, D.C. | Washington | `dca-013.vpn.privado.io` |
| United States | Washington, D.C. | Washington | `dca-014.vpn.privado.io` |
