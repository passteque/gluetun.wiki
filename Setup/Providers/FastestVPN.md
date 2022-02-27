## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=fastestvpn \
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
      - VPN_SERVICE_PROVIDER=fastestvpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=fastestvpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Hostname | TCP | UDP |
| --- | --- | --- | --- |
| Australia | `au-sd-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Australia | `au-sd-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Australia | `au2-sd-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Australia | `au2-sd-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Austria | `at.jumptoserver.com` | ✅ | ✅ |
| Belgium | `bel1.jumptoserver.com` | ✅ | ✅ |
| Belgium | `bel2.jumptoserver.com` | ✅ | ✅ |
| Belgium | `bel3.jumptoserver.com` | ✅ | ✅ |
| Brazil | `br-jp-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Brazil | `br-jp-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Bulgaria | `bg.jumptoserver.com` | ✅ | ✅ |
| Canada | `ca1.jumptoserver.com` | ✅ | ✅ |
| Canada | `ca2.jumptoserver.com` | ✅ | ✅ |
| Czechia | `cz-pr-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Czechia | `cz-pr-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Denmark | `dk.jumptoserver.com` | ✅ | ✅ |
| Finland | `fi-hs-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Finland | `fi-hs-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| France | `fr-rb-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| France | `fr-rb-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Germany | `de1.jumptoserver.com` | ✅ | ✅ |
| Hong.Kong | `hk-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Hong.Kong | `hk-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| India | `in41.jumptoserver.com` | ✅ | ✅ |
| India | `in45.jumptoserver.com` | ✅ | ✅ |
| India | `in50.jumptoserver.com` | ✅ | ✅ |
| India-stream | `in-stream.jumptoserver.com` | ✅ | ✅ |
| Italy | `it.jumptoserver.com` | ✅ | ✅ |
| Japan | `jp-tk-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Japan | `jp-tk-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Luxembourg | `lux1.jumptoserver.com` | ✅ | ✅ |
| Netherlands | `nl.jumptoserver.com` | ✅ | ✅ |
| Netherlands | `nl2.jumptoserver.com` | ✅ | ✅ |
| Netherlands | `nl3.jumptoserver.com` | ✅ | ✅ |
| Norway | `nr-ol-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Norway | `nr-ol-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Poland | `pl2.jumptoserver.com` | ✅ | ✅ |
| Portugal | `pt.jumptoserver.com` | ✅ | ✅ |
| Romania | `ro.jumptoserver.com` | ✅ | ✅ |
| Russia | `russia.jumptoserver.com` | ✅ | ✅ |
| Serbia | `rs.jumptoserver.com` | ✅ | ✅ |
| Singapore | `sg-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Singapore | `sg-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| South.Korea | `kr-so-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| South.Korea | `kr-so-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Spain | `es-bl-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Spain | `es-bl-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Sweden | `se-st-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Sweden | `se-st-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Sweden | `se2.jumptoserver.com` | ✅ | ✅ |
| Switzerland | `ch-zr-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Switzerland | `ch-zr-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| Turkey | `tr-iz-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| Turkey | `tr.jumptoserver.com` | ❌ | ✅ |
| UAE-Dubai | `ue-db-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| UAE-Dubai | `ue-db-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| UK | `uk.jumptoserver.com` | ✅ | ✅ |
| UK | `uk6.jumptoserver.com` | ✅ | ✅ |
| UK-Stream | `uk-stream.jumptoserver.com` | ✅ | ✅ |
| US-Atlanta | `us-at-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| US-Charlotte | `us-cf-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| US-Charlotte | `us-cf-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| US-Chicago | `us-ch1.jumptoserver.com` | ✅ | ✅ |
| US-Chicago | `us-ch2.jumptoserver.com` | ✅ | ✅ |
| US-Dallas | `us-dl-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| US-Dallas | `us-dl-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| US-Denver | `us-dv1.jumptoserver.com` | ✅ | ✅ |
| US-Los.Angeles | `us-la-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| US-Los.Angeles | `us-la-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| US-Miami | `usmia.jumptoserver.com` | ✅ | ✅ |
| US-Netflix | `netflix.jumptoserver.com` | ❌ | ✅ |
| US-New.York | `us-ny-ovtcp-01.jumptoserver.com` | ✅ | ❌ |
| US-New.York | `us-ny-ovudp-01.jumptoserver.com` | ❌ | ✅ |
| US-Phoenix | `us-ph1.jumptoserver.com` | ✅ | ✅ |
| US-Phoenix | `us-ph2.jumptoserver.com` | ✅ | ✅ |
| US-Seattle | `us-se1.jumptoserver.com` | ✅ | ✅ |
| US-St.Louis | `us-st1.jumptoserver.com` | ✅ | ✅ |
| US-St.Louis | `us-st3.jumptoserver.com` | ✅ | ✅ |
| US-St.Louis | `us-st4.jumptoserver.com` | ✅ | ✅ |
| US-St.Louis | `us-st5.jumptoserver.com` | ✅ | ✅ |
| US-Washington | `us-wt.jumptoserver.com` | ✅ | ✅ |
| US-Washington | `us-wt2.jumptoserver.com` | ✅ | ✅ |
