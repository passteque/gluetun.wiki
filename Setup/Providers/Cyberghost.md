## TLDR

1. Follow the steps here: [Client key](Client-key)
1. Follow the steps here: [Client certificate](Client-certificate)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=cyberghost \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-v /yourpath:/gluetun \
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
      - VPNSP=cyberghost
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - REGION=Netherlands
    volumes:
      ./gluetun:/gluetun
```

## Required environment variables

- `VPNSP=cyberghost`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `REGION`: Comma separated list of [regions](#Servers)
- `CYBERGHOST_GROUP`: Comma separated list of [groups](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Region | Group | Hostname |
| --- | --- | --- |
| Albania | Premium TCP Europe | `97-1-al.cg-dialup.net` |
| Albania | Premium UDP Europe | `87-1-al.cg-dialup.net` |
| Algeria | Premium TCP Europe | `97-1-dz.cg-dialup.net` |
| Andorra | Premium UDP Europe | `87-1-ad.cg-dialup.net` |
| Argentina | Premium TCP USA | `93-1-ar.cg-dialup.net` |
| Argentina | Premium UDP USA | `94-1-ar.cg-dialup.net` |
| Armenia | Premium TCP Europe | `97-1-am.cg-dialup.net` |
| Armenia | Premium UDP Europe | `87-1-am.cg-dialup.net` |
| Australia | Premium TCP Asia | `96-1-au.cg-dialup.net` |
| Australia | Premium UDP Asia | `95-1-au.cg-dialup.net` |
| Austria | Premium TCP Europe | `97-1-at.cg-dialup.net` |
| Austria | Premium UDP Europe | `87-1-at.cg-dialup.net` |
| Bahamas | Premium TCP USA | `93-1-bs.cg-dialup.net` |
| Bahamas | Premium UDP USA | `94-1-bs.cg-dialup.net` |
| Bangladesh | Premium TCP Asia | `96-1-bd.cg-dialup.net` |
| Bangladesh | Premium UDP Asia | `95-1-bd.cg-dialup.net` |
| Belarus | Premium TCP Europe | `97-1-by.cg-dialup.net` |
| Belarus | Premium UDP Europe | `87-1-by.cg-dialup.net` |
| Belgium | Premium TCP Europe | `97-1-be.cg-dialup.net` |
| Bosnia and Herzegovina | Premium UDP Europe | `87-1-ba.cg-dialup.net` |
| Brazil | Premium TCP USA | `93-1-br.cg-dialup.net` |
| Bulgaria | Premium UDP Europe | `87-1-bg.cg-dialup.net` |
| Canada | Premium UDP USA | `94-1-ca.cg-dialup.net` |
| Chile | Premium TCP USA | `93-1-cl.cg-dialup.net` |
| Chile | Premium UDP USA | `94-1-cl.cg-dialup.net` |
| China | Premium TCP Asia | `96-1-cn.cg-dialup.net` |
| Colombia | Premium TCP USA | `93-1-co.cg-dialup.net` |
| Costa Rica | Premium TCP USA | `93-1-cr.cg-dialup.net` |
| Costa Rica | Premium UDP USA | `94-1-cr.cg-dialup.net` |
| Croatia | Premium TCP Europe | `97-1-hr.cg-dialup.net` |
| Cyprus | Premium TCP Europe | `97-1-cy.cg-dialup.net` |
| Czech Republic | Premium TCP Europe | `97-1-cz.cg-dialup.net` |
| Czech Republic | Premium UDP Europe | `87-1-cz.cg-dialup.net` |
| Denmark | Premium TCP Europe | `97-1-dk.cg-dialup.net` |
| Denmark | Premium UDP Europe | `87-1-dk.cg-dialup.net` |
| Egypt | Premium TCP Europe | `97-1-eg.cg-dialup.net` |
| Egypt | Premium UDP Europe | `87-1-eg.cg-dialup.net` |
| Estonia | Premium UDP Europe | `87-1-ee.cg-dialup.net` |
| Finland | Premium TCP Europe | `97-1-fi.cg-dialup.net` |
| Finland | Premium UDP Europe | `87-1-fi.cg-dialup.net` |
| France | Premium TCP Europe | `97-1-fr.cg-dialup.net` |
| France | Premium UDP Europe | `87-1-fr.cg-dialup.net` |
| Georgia | Premium TCP Europe | `97-1-ge.cg-dialup.net` |
| Greece | Premium TCP Europe | `97-1-gr.cg-dialup.net` |
| Greece | Premium UDP Europe | `87-1-gr.cg-dialup.net` |
| Greenland | Premium TCP Europe | `97-1-gl.cg-dialup.net` |
| Greenland | Premium UDP Europe | `87-1-gl.cg-dialup.net` |
| Hong Kong | Premium TCP Asia | `96-1-hk.cg-dialup.net` |
| Hong Kong | Premium UDP Asia | `95-1-hk.cg-dialup.net` |
| Hungary | Premium TCP Europe | `97-1-hu.cg-dialup.net` |
| Hungary | Premium UDP Europe | `87-1-hu.cg-dialup.net` |
| Iceland | Premium TCP Europe | `97-1-is.cg-dialup.net` |
| Iceland | Premium UDP Europe | `87-1-is.cg-dialup.net` |
| India | Premium TCP Europe | `97-1-in.cg-dialup.net` |
| Indonesia | Premium TCP Asia | `96-1-id.cg-dialup.net` |
| Indonesia | Premium UDP Asia | `95-1-id.cg-dialup.net` |
| Ireland | Premium TCP Europe | `97-1-ie.cg-dialup.net` |
| Ireland | Premium UDP Europe | `87-1-ie.cg-dialup.net` |
| Isle of Man | Premium TCP Europe | `97-1-im.cg-dialup.net` |
| Israel | Premium UDP Europe | `87-1-il.cg-dialup.net` |
| Italy | Premium TCP Europe | `97-1-it.cg-dialup.net` |
| Italy | Premium UDP Europe | `87-1-it.cg-dialup.net` |
| Japan | Premium TCP Asia | `96-1-jp.cg-dialup.net` |
| Japan | Premium UDP Asia | `95-1-jp.cg-dialup.net` |
| Kazakhstan | Premium TCP Europe | `97-1-kz.cg-dialup.net` |
| Kazakhstan | Premium UDP Europe | `87-1-kz.cg-dialup.net` |
| Korea | Premium TCP Asia | `96-1-kr.cg-dialup.net` |
| Korea | Premium UDP Asia | `95-1-kr.cg-dialup.net` |
| Latvia | Premium TCP Europe | `97-1-lv.cg-dialup.net` |
| Latvia | Premium UDP Europe | `87-1-lv.cg-dialup.net` |
| Liechtenstein | Premium TCP Europe | `97-1-li.cg-dialup.net` |
| Liechtenstein | Premium UDP Europe | `87-1-li.cg-dialup.net` |
| Lithuania | Premium TCP Europe | `97-1-lt.cg-dialup.net` |
| Lithuania | Premium UDP Europe | `87-1-lt.cg-dialup.net` |
| Luxembourg | Premium UDP Europe | `87-1-lu.cg-dialup.net` |
| Macao | Premium TCP Asia | `96-1-mo.cg-dialup.net` |
| Macedonia | Premium UDP Europe | `87-1-mk.cg-dialup.net` |
| Malaysia | Premium UDP Asia | `95-1-my.cg-dialup.net` |
| Malta | Premium TCP Europe | `97-1-mt.cg-dialup.net` |
| Malta | Premium UDP Europe | `87-1-mt.cg-dialup.net` |
| Mexico | Premium TCP USA | `93-1-mx.cg-dialup.net` |
| Mexico | Premium UDP USA | `94-1-mx.cg-dialup.net` |
| Moldova | Premium TCP Europe | `97-1-md.cg-dialup.net` |
| Moldova | Premium UDP Europe | `87-1-md.cg-dialup.net` |
| Monaco | Premium TCP Europe | `97-1-mc.cg-dialup.net` |
| Monaco | Premium UDP Europe | `87-1-mc.cg-dialup.net` |
| Mongolia | Premium UDP Asia | `95-1-mn.cg-dialup.net` |
| Montenegro | Premium UDP Europe | `87-1-me.cg-dialup.net` |
| Morocco | Premium TCP Europe | `97-1-ma.cg-dialup.net` |
| Morocco | Premium UDP Europe | `87-1-ma.cg-dialup.net` |
| Netherlands | Premium TCP Europe | `97-1-nl.cg-dialup.net` |
| Netherlands | Premium UDP Europe | `87-1-nl.cg-dialup.net` |
| New Zealand | Premium TCP Asia | `96-1-nz.cg-dialup.net` |
| New Zealand | Premium UDP Asia | `95-1-nz.cg-dialup.net` |
| Nigeria | Premium TCP Europe | `97-1-ng.cg-dialup.net` |
| Nigeria | Premium UDP Europe | `87-1-ng.cg-dialup.net` |
| Norway | Premium TCP Europe | `97-1-no.cg-dialup.net` |
| Norway | Premium UDP Europe | `87-1-no.cg-dialup.net` |
| Pakistan | Premium UDP Asia | `95-1-pk.cg-dialup.net` |
| Philippines | Premium TCP Asia | `96-1-ph.cg-dialup.net` |
| Philippines | Premium UDP Asia | `95-1-ph.cg-dialup.net` |
| Poland | Premium UDP Europe | `87-1-pl.cg-dialup.net` |
| Portugal | Premium TCP Europe | `97-1-pt.cg-dialup.net` |
| Portugal | Premium UDP Europe | `87-1-pt.cg-dialup.net` |
| Qatar | Premium TCP Europe | `97-1-qa.cg-dialup.net` |
| Qatar | Premium UDP Europe | `87-1-qa.cg-dialup.net` |
| Russian Federation | Premium UDP Europe | `87-1-ru.cg-dialup.net` |
| Saudi Arabia | Premium TCP Europe | `97-1-sa.cg-dialup.net` |
| Serbia | Premium TCP Europe | `97-1-rs.cg-dialup.net` |
| Serbia | Premium UDP Europe | `87-1-rs.cg-dialup.net` |
| Singapore | Premium TCP Asia | `96-1-sg.cg-dialup.net` |
| Slovakia | Premium UDP Europe | `87-1-sk.cg-dialup.net` |
| Slovenia | Premium TCP Europe | `97-1-si.cg-dialup.net` |
| South Africa | Premium TCP Asia | `96-1-za.cg-dialup.net` |
| South Africa | Premium TCP Europe | `97-1-za.cg-dialup.net` |
| South Africa | Premium UDP Asia | `95-1-za.cg-dialup.net` |
| Spain | Premium TCP Europe | `97-1-es.cg-dialup.net` |
| Spain | Premium UDP Europe | `87-1-es.cg-dialup.net` |
| Sri Lanka | Premium UDP Europe | `87-1-lk.cg-dialup.net` |
| Sweden | Premium TCP Europe | `97-1-se.cg-dialup.net` |
| Switzerland | Premium TCP Europe | `97-1-ch.cg-dialup.net` |
| Switzerland | Premium UDP Europe | `87-1-ch.cg-dialup.net` |
| Taiwan | Premium TCP Asia | `96-1-tw.cg-dialup.net` |
| Taiwan | Premium UDP Asia | `95-1-tw.cg-dialup.net` |
| Thailand | Premium TCP Asia | `96-1-th.cg-dialup.net` |
| Turkey | Premium UDP Europe | `87-1-tr.cg-dialup.net` |
| Ukraine | Premium TCP Europe | `97-1-ua.cg-dialup.net` |
| Ukraine | Premium UDP Europe | `87-1-ua.cg-dialup.net` |
| United Arab Emirates | Premium TCP Europe | `97-1-ae.cg-dialup.net` |
| United Arab Emirates | Premium UDP Europe | `87-1-ae.cg-dialup.net` |
| United Kingdom | Premium UDP Europe | `87-1-gb.cg-dialup.net` |
| United States | Premium UDP USA | `94-1-us.cg-dialup.net` |
| Venezuela | Premium UDP USA | `94-1-ve.cg-dialup.net` |
| Vietnam | Premium TCP Asia | `96-1-vn.cg-dialup.net` |
| Vietnam | Premium UDP Asia | `95-1-vn.cg-dialup.net` |
