## TLDR

💁 To use with Wireguard, see [Wireguard#Custom-setup](Wireguard#Custom-setup).

For OpenVPN:

1. Follow the steps here: [Client key](OpenVPN-client-key)
1. Follow the steps here: [Client certificate](OpenVPN-client-certificate)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER="vpn unlimited" \
-v /yourpath/gluetun:/gluetun \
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
      - VPN_SERVICE_PROVIDER=vpn unlimited
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
    volumes:
      - ./gluetun:/gluetun
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=vpn unlimited`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_REGIONS`: Comma separated list of [regions](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | City | Hostname | Free tier | Streaming | TCP | UDP |
| --- | --- | --- | --- | --- | --- | --- |
| Argentina |  | `ar.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Australia | Sydney | `au-syd.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Austria |  | `at.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Belarus |  | `by.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Belgium |  | `be.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Bosnia and Herzegovina |  | `ba.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Brazil |  | `br.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Bulgaria |  | `bg.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Canada |  | `ca.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Canada | Toronto | `ca-tr.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Canada | Vancouver | `ca-vn.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Costa Rica |  | `cr.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Croatia |  | `hr.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Cyprus |  | `cy.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Czech Republic |  | `cz.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Denmark |  | `dk.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Estonia |  | `ee.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Finland |  | `fi.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| France |  | `fr.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| France | Roubaix | `fr-rbx.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Germany |  | `de.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Germany | Düsseldorf | `de-dus.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Greece |  | `gr.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Hungary |  | `hu.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Iceland |  | `is.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| India |  | `in.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| India | Karnataka | `in-ka.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Ireland | Dublin | `ie-dub.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Isle of Man |  | `im.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Israel |  | `il.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Italy | Milan | `it-mil.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Japan |  | `jp.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Korea |  | `kr.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Kuala Lumpur |  | `mys.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Latvia |  | `lv.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Libya |  | `ly.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Lithuania |  | `lt.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Mexico |  | `mx.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Moldova |  | `md.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Netherlands |  | `nl.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| New Zealand |  | `nz.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Norway |  | `no.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Oman |  | `om.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Poland |  | `pl.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Portugal |  | `pt.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Romania |  | `ro.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Serbia |  | `rs.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Singapore |  | `sg-free.vpnunlimitedapp.com` | ✅ | ❌ | ❌ | ✅ |
| Singapore |  | `sg.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Slovakia |  | `sk.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Slovenia |  | `si.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| South Africa |  | `za.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Spain |  | `es.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Sweden |  | `se.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Switzerland |  | `ch.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Thailand |  | `th.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Turkey |  | `tr.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United Arab Emirates |  | `ae.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United Kingdom |  | `uk.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United Kingdom | London | `uk-cv.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United Kingdom | London | `uk-lon.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States |  | `us-stream.vpnunlimitedapp.com` | ❌ | ✅ | ❌ | ✅ |
| United States |  | `us.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Chicago | `us-chi.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Dallas | `us-dal.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Denver | `us-den.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Houston | `us-hou.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Las Vegas | `us-lv.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Los Angeles | `us-la.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Miami | `us-mia.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | New York | `us-ny-free.vpnunlimitedapp.com` | ✅ | ❌ | ❌ | ✅ |
| United States | New York | `us-ny.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Saint Louis | `us-sl.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Salt Lake City | `us-slc.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| United States | Seattle | `us-sea.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
| Vietnam |  | `vn.vpnunlimitedapp.com` | ❌ | ❌ | ❌ | ✅ |
