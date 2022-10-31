## TLDR

1. Follow the steps here: [Client key](OpenVPN-client-key)
1. Follow the steps here: [Client certificate](OpenVPN-client-certificate)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=cyberghost \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-v /yourpath:/gluetun \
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
      - VPN_SERVICE_PROVIDER=cyberghost
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
    volumes:
      - ./gluetun:/gluetun
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=cyberghost`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Hostname | TCP | UDP |
| --- | --- | --- | --- |
| Albania | `87-1-al.cg-dialup.net` | ❌ | ✅ |
| Albania | `97-1-al.cg-dialup.net` | ✅ | ❌ |
| Algeria | `87-1-dz.cg-dialup.net` | ❌ | ✅ |
| Algeria | `97-1-dz.cg-dialup.net` | ✅ | ❌ |
| Andorra | `87-1-ad.cg-dialup.net` | ❌ | ✅ |
| Andorra | `97-1-ad.cg-dialup.net` | ✅ | ❌ |
| Argentina | `87-1-ar.cg-dialup.net` | ❌ | ✅ |
| Argentina | `97-1-ar.cg-dialup.net` | ✅ | ❌ |
| Armenia | `87-1-am.cg-dialup.net` | ❌ | ✅ |
| Armenia | `97-1-am.cg-dialup.net` | ✅ | ❌ |
| Australia | `87-1-au.cg-dialup.net` | ❌ | ✅ |
| Australia | `97-1-au.cg-dialup.net` | ✅ | ❌ |
| Austria | `87-1-at.cg-dialup.net` | ❌ | ✅ |
| Austria | `97-1-at.cg-dialup.net` | ✅ | ❌ |
| Bahamas | `87-1-bs.cg-dialup.net` | ❌ | ✅ |
| Bahamas | `97-1-bs.cg-dialup.net` | ✅ | ❌ |
| Bangladesh | `87-1-bd.cg-dialup.net` | ❌ | ✅ |
| Bangladesh | `97-1-bd.cg-dialup.net` | ✅ | ❌ |
| Belarus | `87-1-by.cg-dialup.net` | ❌ | ✅ |
| Belarus | `97-1-by.cg-dialup.net` | ✅ | ❌ |
| Belgium | `87-1-be.cg-dialup.net` | ❌ | ✅ |
| Belgium | `97-1-be.cg-dialup.net` | ✅ | ❌ |
| Bosnia and Herzegovina | `87-1-ba.cg-dialup.net` | ❌ | ✅ |
| Bosnia and Herzegovina | `97-1-ba.cg-dialup.net` | ✅ | ❌ |
| Brazil | `87-1-br.cg-dialup.net` | ❌ | ✅ |
| Brazil | `97-1-br.cg-dialup.net` | ✅ | ❌ |
| Bulgaria | `87-1-bg.cg-dialup.net` | ❌ | ✅ |
| Bulgaria | `97-1-bg.cg-dialup.net` | ✅ | ❌ |
| Cambodia | `87-1-kh.cg-dialup.net` | ❌ | ✅ |
| Cambodia | `97-1-kh.cg-dialup.net` | ✅ | ❌ |
| Canada | `87-1-ca.cg-dialup.net` | ❌ | ✅ |
| Canada | `97-1-ca.cg-dialup.net` | ✅ | ❌ |
| Chile | `87-1-cl.cg-dialup.net` | ❌ | ✅ |
| Chile | `97-1-cl.cg-dialup.net` | ✅ | ❌ |
| China | `87-1-cn.cg-dialup.net` | ❌ | ✅ |
| China | `97-1-cn.cg-dialup.net` | ✅ | ❌ |
| Colombia | `87-1-co.cg-dialup.net` | ❌ | ✅ |
| Colombia | `97-1-co.cg-dialup.net` | ✅ | ❌ |
| Costa Rica | `87-1-cr.cg-dialup.net` | ❌ | ✅ |
| Costa Rica | `97-1-cr.cg-dialup.net` | ✅ | ❌ |
| Croatia | `87-1-hr.cg-dialup.net` | ❌ | ✅ |
| Croatia | `97-1-hr.cg-dialup.net` | ✅ | ❌ |
| Cyprus | `87-1-cy.cg-dialup.net` | ❌ | ✅ |
| Cyprus | `97-1-cy.cg-dialup.net` | ✅ | ❌ |
| Czech Republic | `87-1-cz.cg-dialup.net` | ❌ | ✅ |
| Czech Republic | `97-1-cz.cg-dialup.net` | ✅ | ❌ |
| Denmark | `87-1-dk.cg-dialup.net` | ❌ | ✅ |
| Denmark | `97-1-dk.cg-dialup.net` | ✅ | ❌ |
| Egypt | `87-1-eg.cg-dialup.net` | ❌ | ✅ |
| Egypt | `97-1-eg.cg-dialup.net` | ✅ | ❌ |
| Estonia | `87-1-ee.cg-dialup.net` | ❌ | ✅ |
| Estonia | `97-1-ee.cg-dialup.net` | ✅ | ❌ |
| Finland | `87-1-fi.cg-dialup.net` | ❌ | ✅ |
| Finland | `97-1-fi.cg-dialup.net` | ✅ | ❌ |
| France | `87-1-fr.cg-dialup.net` | ❌ | ✅ |
| France | `97-1-fr.cg-dialup.net` | ✅ | ❌ |
| Georgia | `87-1-ge.cg-dialup.net` | ❌ | ✅ |
| Georgia | `97-1-ge.cg-dialup.net` | ✅ | ❌ |
| Germany | `87-1-de.cg-dialup.net` | ❌ | ✅ |
| Germany | `97-1-de.cg-dialup.net` | ✅ | ❌ |
| Greece | `87-1-gr.cg-dialup.net` | ❌ | ✅ |
| Greece | `97-1-gr.cg-dialup.net` | ✅ | ❌ |
| Greenland | `87-1-gl.cg-dialup.net` | ❌ | ✅ |
| Greenland | `97-1-gl.cg-dialup.net` | ✅ | ❌ |
| Hong Kong | `87-1-hk.cg-dialup.net` | ❌ | ✅ |
| Hong Kong | `97-1-hk.cg-dialup.net` | ✅ | ❌ |
| Hungary | `87-1-hu.cg-dialup.net` | ❌ | ✅ |
| Hungary | `97-1-hu.cg-dialup.net` | ✅ | ❌ |
| Iceland | `87-1-is.cg-dialup.net` | ❌ | ✅ |
| Iceland | `97-1-is.cg-dialup.net` | ✅ | ❌ |
| India | `87-1-in.cg-dialup.net` | ❌ | ✅ |
| India | `97-1-in.cg-dialup.net` | ✅ | ❌ |
| Indonesia | `87-1-id.cg-dialup.net` | ❌ | ✅ |
| Indonesia | `97-1-id.cg-dialup.net` | ✅ | ❌ |
| Iran | `87-1-ir.cg-dialup.net` | ❌ | ✅ |
| Iran | `97-1-ir.cg-dialup.net` | ✅ | ❌ |
| Ireland | `87-1-ie.cg-dialup.net` | ❌ | ✅ |
| Ireland | `97-1-ie.cg-dialup.net` | ✅ | ❌ |
| Isle of Man | `87-1-im.cg-dialup.net` | ❌ | ✅ |
| Isle of Man | `97-1-im.cg-dialup.net` | ✅ | ❌ |
| Israel | `87-1-il.cg-dialup.net` | ❌ | ✅ |
| Israel | `97-1-il.cg-dialup.net` | ✅ | ❌ |
| Italy | `87-1-it.cg-dialup.net` | ❌ | ✅ |
| Italy | `97-1-it.cg-dialup.net` | ✅ | ❌ |
| Japan | `87-1-jp.cg-dialup.net` | ❌ | ✅ |
| Japan | `97-1-jp.cg-dialup.net` | ✅ | ❌ |
| Kazakhstan | `87-1-kz.cg-dialup.net` | ❌ | ✅ |
| Kazakhstan | `97-1-kz.cg-dialup.net` | ✅ | ❌ |
| Kenya | `87-1-ke.cg-dialup.net` | ❌ | ✅ |
| Kenya | `97-1-ke.cg-dialup.net` | ✅ | ❌ |
| Korea | `87-1-kr.cg-dialup.net` | ❌ | ✅ |
| Korea | `97-1-kr.cg-dialup.net` | ✅ | ❌ |
| Latvia | `87-1-lv.cg-dialup.net` | ❌ | ✅ |
| Latvia | `97-1-lv.cg-dialup.net` | ✅ | ❌ |
| Liechtenstein | `87-1-li.cg-dialup.net` | ❌ | ✅ |
| Liechtenstein | `97-1-li.cg-dialup.net` | ✅ | ❌ |
| Lithuania | `87-1-lt.cg-dialup.net` | ❌ | ✅ |
| Lithuania | `97-1-lt.cg-dialup.net` | ✅ | ❌ |
| Luxembourg | `87-1-lu.cg-dialup.net` | ❌ | ✅ |
| Luxembourg | `97-1-lu.cg-dialup.net` | ✅ | ❌ |
| Macao | `87-1-mo.cg-dialup.net` | ❌ | ✅ |
| Macao | `97-1-mo.cg-dialup.net` | ✅ | ❌ |
| Macedonia | `87-1-mk.cg-dialup.net` | ❌ | ✅ |
| Macedonia | `97-1-mk.cg-dialup.net` | ✅ | ❌ |
| Malaysia | `87-1-my.cg-dialup.net` | ❌ | ✅ |
| Malaysia | `97-1-my.cg-dialup.net` | ✅ | ❌ |
| Malta | `87-1-mt.cg-dialup.net` | ❌ | ✅ |
| Malta | `97-1-mt.cg-dialup.net` | ✅ | ❌ |
| Mexico | `87-1-mx.cg-dialup.net` | ❌ | ✅ |
| Mexico | `97-1-mx.cg-dialup.net` | ✅ | ❌ |
| Moldova | `87-1-md.cg-dialup.net` | ❌ | ✅ |
| Moldova | `97-1-md.cg-dialup.net` | ✅ | ❌ |
| Monaco | `87-1-mc.cg-dialup.net` | ❌ | ✅ |
| Monaco | `97-1-mc.cg-dialup.net` | ✅ | ❌ |
| Mongolia | `87-1-mn.cg-dialup.net` | ❌ | ✅ |
| Mongolia | `97-1-mn.cg-dialup.net` | ✅ | ❌ |
| Montenegro | `87-1-me.cg-dialup.net` | ❌ | ✅ |
| Montenegro | `97-1-me.cg-dialup.net` | ✅ | ❌ |
| Morocco | `87-1-ma.cg-dialup.net` | ❌ | ✅ |
| Morocco | `97-1-ma.cg-dialup.net` | ✅ | ❌ |
| Netherlands | `87-1-nl.cg-dialup.net` | ❌ | ✅ |
| Netherlands | `97-1-nl.cg-dialup.net` | ✅ | ❌ |
| New Zealand | `87-1-nz.cg-dialup.net` | ❌ | ✅ |
| New Zealand | `97-1-nz.cg-dialup.net` | ✅ | ❌ |
| Nigeria | `87-1-ng.cg-dialup.net` | ❌ | ✅ |
| Nigeria | `97-1-ng.cg-dialup.net` | ✅ | ❌ |
| Norway | `87-1-no.cg-dialup.net` | ❌ | ✅ |
| Norway | `97-1-no.cg-dialup.net` | ✅ | ❌ |
| Pakistan | `87-1-pk.cg-dialup.net` | ❌ | ✅ |
| Pakistan | `97-1-pk.cg-dialup.net` | ✅ | ❌ |
| Panama | `87-1-pa.cg-dialup.net` | ❌ | ✅ |
| Panama | `97-1-pa.cg-dialup.net` | ✅ | ❌ |
| Philippines | `87-1-ph.cg-dialup.net` | ❌ | ✅ |
| Philippines | `97-1-ph.cg-dialup.net` | ✅ | ❌ |
| Poland | `87-1-pl.cg-dialup.net` | ❌ | ✅ |
| Poland | `97-1-pl.cg-dialup.net` | ✅ | ❌ |
| Portugal | `87-1-pt.cg-dialup.net` | ❌ | ✅ |
| Portugal | `97-1-pt.cg-dialup.net` | ✅ | ❌ |
| Qatar | `87-1-qa.cg-dialup.net` | ❌ | ✅ |
| Qatar | `97-1-qa.cg-dialup.net` | ✅ | ❌ |
| Romania | `87-1-ro.cg-dialup.net` | ❌ | ✅ |
| Romania | `87-8-ro.cg-dialup.net` | ❌ | ✅ |
| Romania | `97-1-ro.cg-dialup.net` | ✅ | ❌ |
| Romania | `97-8-ro.cg-dialup.net` | ✅ | ❌ |
| Russian Federation | `87-1-ru.cg-dialup.net` | ❌ | ✅ |
| Russian Federation | `97-1-ru.cg-dialup.net` | ✅ | ❌ |
| Saudi Arabia | `87-1-sa.cg-dialup.net` | ❌ | ✅ |
| Saudi Arabia | `97-1-sa.cg-dialup.net` | ✅ | ❌ |
| Serbia | `87-1-rs.cg-dialup.net` | ❌ | ✅ |
| Serbia | `97-1-rs.cg-dialup.net` | ✅ | ❌ |
| Singapore | `87-1-sg.cg-dialup.net` | ❌ | ✅ |
| Singapore | `97-1-sg.cg-dialup.net` | ✅ | ❌ |
| Slovakia | `87-1-sk.cg-dialup.net` | ❌ | ✅ |
| Slovakia | `97-1-sk.cg-dialup.net` | ✅ | ❌ |
| Slovenia | `87-1-si.cg-dialup.net` | ❌ | ✅ |
| Slovenia | `97-1-si.cg-dialup.net` | ✅ | ❌ |
| South Africa | `87-1-za.cg-dialup.net` | ❌ | ✅ |
| South Africa | `97-1-za.cg-dialup.net` | ✅ | ❌ |
| Spain | `87-1-es.cg-dialup.net` | ❌ | ✅ |
| Spain | `97-1-es.cg-dialup.net` | ✅ | ❌ |
| Sri Lanka | `87-1-lk.cg-dialup.net` | ❌ | ✅ |
| Sri Lanka | `97-1-lk.cg-dialup.net` | ✅ | ❌ |
| Sweden | `87-1-se.cg-dialup.net` | ❌ | ✅ |
| Sweden | `97-1-se.cg-dialup.net` | ✅ | ❌ |
| Switzerland | `87-1-ch.cg-dialup.net` | ❌ | ✅ |
| Switzerland | `97-1-ch.cg-dialup.net` | ✅ | ❌ |
| Taiwan | `87-1-tw.cg-dialup.net` | ❌ | ✅ |
| Taiwan | `97-1-tw.cg-dialup.net` | ✅ | ❌ |
| Thailand | `87-1-th.cg-dialup.net` | ❌ | ✅ |
| Thailand | `97-1-th.cg-dialup.net` | ✅ | ❌ |
| Turkey | `87-1-tr.cg-dialup.net` | ❌ | ✅ |
| Turkey | `97-1-tr.cg-dialup.net` | ✅ | ❌ |
| Ukraine | `87-1-ua.cg-dialup.net` | ❌ | ✅ |
| Ukraine | `97-1-ua.cg-dialup.net` | ✅ | ❌ |
| United Arab Emirates | `87-1-ae.cg-dialup.net` | ❌ | ✅ |
| United Arab Emirates | `97-1-ae.cg-dialup.net` | ✅ | ❌ |
| United Kingdom | `87-1-gb.cg-dialup.net` | ❌ | ✅ |
| United Kingdom | `97-1-gb.cg-dialup.net` | ✅ | ❌ |
| United States | `87-1-us.cg-dialup.net` | ❌ | ✅ |
| United States | `97-1-us.cg-dialup.net` | ✅ | ❌ |
| Venezuela | `87-1-ve.cg-dialup.net` | ❌ | ✅ |
| Venezuela | `97-1-ve.cg-dialup.net` | ✅ | ❌ |
| Vietnam | `87-1-vn.cg-dialup.net` | ❌ | ✅ |
| Vietnam | `97-1-vn.cg-dialup.net` | ✅ | ❌ |
