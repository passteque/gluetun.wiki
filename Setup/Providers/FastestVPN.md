## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=fastestvpn \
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
      - VPNSP=fastestvpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - COUNTRY=Netherlands
```

## Required environment variables

- `VPNSP=fastestvpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `COUNTRY`: Comma separated list of [countries](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Hostname | UDP | TCP |
| --- | --- | --- | --- |
| Australia | au-sd-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Australia | au-sd-ovudp-01.jumptoserver.com | [x] | [ ] |
| Australia | au2-sd-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Australia | au2-sd-ovudp-01.jumptoserver.com | [x] | [ ] |
| Austria | at.jumptoserver.com | [x] | [x] |
| Belgium | bel1.jumptoserver.com | [x] | [x] |
| Belgium | bel2.jumptoserver.com | [x] | [x] |
| Belgium | bel3.jumptoserver.com | [x] | [x] |
| Brazil | br-jp-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Brazil | br-jp-ovudp-01.jumptoserver.com | [x] | [ ] |
| Bulgaria | bg.jumptoserver.com | [x] | [x] |
| Canada | canada.jumptoserver.com | [x] | [x] |
| Czechia | cz-pr-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Czechia | cz-pr-ovudp-01.jumptoserver.com | [x] | [ ] |
| Denmark | dk.jumptoserver.com | [x] | [x] |
| Finland | fi-hs-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Finland | fi-hs-ovudp-01.jumptoserver.com | [x] | [ ] |
| France | fr-rb-ovtcp-01.jumptoserver.com | [ ] | [x] |
| France | fr-rb-ovudp-01.jumptoserver.com | [x] | [ ] |
| Germany | de1.jumptoserver.com | [x] | [x] |
| Hong.Kong | hk-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Hong.Kong | hk-ovudp-01.jumptoserver.com | [x] | [ ] |
| India | in50.jumptoserver.com | [x] | [x] |
| India-Stream | in-stream.jumptoserver.com | [x] | [x] |
| Italy | it.jumptoserver.com | [x] | [x] |
| Japan | jp-tk-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Japan | jp-tk-ovudp-01.jumptoserver.com | [x] | [ ] |
| Luxembourg | lux1.jumptoserver.com | [x] | [x] |
| Netherlands | nl.jumptoserver.com | [x] | [x] |
| Netherlands | nl2.jumptoserver.com | [x] | [x] |
| Netherlands | nl3.jumptoserver.com | [x] | [x] |
| Norway | nr-ol-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Norway | nr-ol-ovudp-01.jumptoserver.com | [x] | [ ] |
| Poland | pl2.jumptoserver.com | [x] | [x] |
| Portugal | pt.jumptoserver.com | [x] | [x] |
| Romania | ro.jumptoserver.com | [x] | [x] |
| Russia | russia.jumptoserver.com | [x] | [x] |
| Serbia | rs.jumptoserver.com | [x] | [x] |
| Singapore | sg-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Singapore | sg-ovudp-01.jumptoserver.com | [x] | [ ] |
| South.Korea | kr-so-ovtcp-01.jumptoserver.com | [ ] | [x] |
| South.Korea | kr-so-ovudp-01.jumptoserver.com | [x] | [ ] |
| Spain | es-bl-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Spain | es-bl-ovudp-01.jumptoserver.com | [x] | [ ] |
| Sweden | se-st-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Sweden | se-st-ovudp-01.jumptoserver.com | [x] | [ ] |
| Sweden | se2.jumptoserver.com | [x] | [x] |
| Switzerland | ch-zr-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Switzerland | ch-zr-ovudp-01.jumptoserver.com | [x] | [ ] |
| Turkey | tr-iz-ovtcp-01.jumptoserver.com | [ ] | [x] |
| Turkey | tr.jumptoserver.com | [x] | [ ] |
| UAE-Dubai | ue-db-ovtcp-01.jumptoserver.com | [ ] | [x] |
| UAE-Dubai | ue-db-ovudp-01.jumptoserver.com | [x] | [ ] |
| UK | uk.jumptoserver.com | [x] | [x] |
| UK | uk6.jumptoserver.com | [x] | [x] |
| UK-Stream | uk-stream.jumptoserver.com | [x] | [x] |
| US-Atlanta | us-at-ovtcp-01.jumptoserver.com | [ ] | [x] |
| US-Atlanta | us-at-ovudp-01.jumptoserver.com | [x] | [ ] |
| US-Charlotte | us-cf-ovtcp-01.jumptoserver.com | [ ] | [x] |
| US-Charlotte | us-cf-ovudp-01.jumptoserver.com | [x] | [ ] |
| US-Chicago | us-ch1.jumptoserver.com | [x] | [x] |
| US-Chicago | us-ch2.jumptoserver.com | [x] | [x] |
| US-Dallas | us-dl-ovtcp-01.jumptoserver.com | [ ] | [x] |
| US-Dallas | us-dl-ovudp-01.jumptoserver.com | [x] | [ ] |
| US-Denver | us-dv1.jumptoserver.com | [x] | [x] |
| US-Los.Angeles | us-la-ovtcp-01.jumptoserver.com | [ ] | [x] |
| US-Los.Angeles | us-la-ovudp-01.jumptoserver.com | [x] | [ ] |
| US-Miami | us-mi-ovtcp-01.jumptoserver.com | [ ] | [x] |
| US-Miami | us-mi-ovudp-01.jumptoserver.com | [x] | [ ] |
| US-Netflix | netflix.jumptoserver.com | [x] | [ ] |
| US-New.York | us-ny-ovtcp-01.jumptoserver.com | [ ] | [x] |
| US-New.York | us-ny-ovudp-01.jumptoserver.com | [x] | [ ] |
| US-Phoenix | us-ph1.jumptoserver.com | [x] | [x] |
| US-Seattle | us-se1.jumptoserver.com | [x] | [x] |
| US-St.Louis | us-st1.jumptoserver.com | [x] | [x] |
| US-St.Louis | us-st3.jumptoserver.com | [x] | [x] |
| US-St.Louis | us-st4.jumptoserver.com | [x] | [x] |
| US-St.Louis | us-st5.jumptoserver.com | [x] | [x] |
| US-Washington | us-wt.jumptoserver.com | [x] | [x] |
