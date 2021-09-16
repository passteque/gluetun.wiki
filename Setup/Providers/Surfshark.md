## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=surfshark \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e REGION=Netherlands qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPNSP=surfshark
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - REGION=Netherlands
```

## Required environment variables

- `VPNSP=surfshark`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `REGION`: Comma separated list of [regions](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)

## Multi hop regions

Simply set the `REGION` environment variable using one of the following:

- Australia US
- Canada US
- Germany Singapour
- Germany UK
- France Sweden
- India UK
- Netherlands US
- Singapore Hong Kong
- UK Germany
- UK France
- US Netherlands
- US Portugal

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Region | Hostname |
| --- | --- |
| Albania | `al-tia.prod.surfshark.com` |
| Argentina Buenos Aires | `ar-bua.prod.surfshark.com` |
| Australia Adelaide | `au-adl.prod.surfshark.com` |
| Australia Brisbane | `au-bne.prod.surfshark.com` |
| Australia Melbourne | `au-mel.prod.surfshark.com` |
| Australia Perth | `au-per.prod.surfshark.com` |
| Australia Sydney | `au-syd.prod.surfshark.com` |
| Australia US | `au-us.prod.surfshark.com` |
| Austria | `at-vie.prod.surfshark.com` |
| Azerbaijan | `az-bak.prod.surfshark.com` |
| Belgium | `be-bru.prod.surfshark.com` |
| Bosnia and Herzegovina | `ba-sjj.prod.surfshark.com` |
| Brazil | `br-sao.prod.surfshark.com` |
| Bulgaria | `bg-sof.prod.surfshark.com` |
| Canada Montreal | `ca-mon.prod.surfshark.com` |
| Canada Toronto | `ca-tor.prod.surfshark.com` |
| Canada Toronto mp001 | `ca-tor-mp001.prod.surfshark.com` |
| Canada US | `ca-us.prod.surfshark.com` |
| Canada Vancouver | `ca-van.prod.surfshark.com` |
| Chile | `cl-san.prod.surfshark.com` |
| Colombia | `co-bog.prod.surfshark.com` |
| Costa Rica | `cr-sjn.prod.surfshark.com` |
| Croatia | `hr-zag.prod.surfshark.com` |
| Cyprus | `cy-nic.prod.surfshark.com` |
| Czech Republic | `cz-prg.prod.surfshark.com` |
| Denmark | `dk-cph.prod.surfshark.com` |
| Estonia | `ee-tll.prod.surfshark.com` |
| Finland | `fi-hel.prod.surfshark.com` |
| France Bordeaux | `fr-bod.prod.surfshark.com` |
| France Marseilles | `fr-mrs.prod.surfshark.com` |
| France Paris | `fr-par.prod.surfshark.com` |
| France Sweden | `fr-se.prod.surfshark.com` |
| Germany Berlin | `de-ber.prod.surfshark.com` |
| Germany Frankfurt am Main | `de-fra.prod.surfshark.com` |
| Germany Frankfurt am Main st001 | `de-fra-st001.prod.surfshark.com` |
| Germany Frankfurt am Main st002 | `de-fra-st002.prod.surfshark.com` |
| Germany Frankfurt am Main st003 | `de-fra-st003.prod.surfshark.com` |
| Germany Frankfurt am Main st004 | `de-fra-st004.prod.surfshark.com` |
| Germany Frankfurt am Main st005 | `de-fra-st005.prod.surfshark.com` |
| Germany Frankfurt mp001 | `de-fra-mp001.prod.surfshark.com` |
| Germany Munich | `de-muc.prod.surfshark.com` |
| Germany Nuremberg | `de-nue.prod.surfshark.com` |
| Germany Singapour | `de-sg.prod.surfshark.com` |
| Greece | `gr-ath.prod.surfshark.com` |
| Hong Kong | `hk-hkg.prod.surfshark.com` |
| Hungary | `hu-bud.prod.surfshark.com` |
| Iceland | `is-rkv.prod.surfshark.com` |
| India Chennai | `in-chn.prod.surfshark.com` |
| India Indore | `in-idr.prod.surfshark.com` |
| India Mumbai | `in-mum.prod.surfshark.com` |
| India UK | `in-uk.prod.surfshark.com` |
| Indonesia | `id-jak.prod.surfshark.com` |
| Ireland | `ie-dub.prod.surfshark.com` |
| Israel | `il-tlv.prod.surfshark.com` |
| Italy Milan | `it-mil.prod.surfshark.com` |
| Italy Rome | `it-rom.prod.surfshark.com` |
| Japan Tokyo | `jp-tok.prod.surfshark.com` |
| Japan Tokyo st001 | `jp-tok-st001.prod.surfshark.com` |
| Japan Tokyo st002 | `jp-tok-st002.prod.surfshark.com` |
| Japan Tokyo st003 | `jp-tok-st003.prod.surfshark.com` |
| Japan Tokyo st004 | `jp-tok-st004.prod.surfshark.com` |
| Japan Tokyo st005 | `jp-tok-st005.prod.surfshark.com` |
| Japan Tokyo st006 | `jp-tok-st006.prod.surfshark.com` |
| Japan Tokyo st007 | `jp-tok-st007.prod.surfshark.com` |
| Japan Tokyo st008 | `jp-tok-st008.prod.surfshark.com` |
| Japan Tokyo st009 | `jp-tok-st009.prod.surfshark.com` |
| Japan Tokyo st010 | `jp-tok-st010.prod.surfshark.com` |
| Japan Tokyo st011 | `jp-tok-st011.prod.surfshark.com` |
| Japan Tokyo st012 | `jp-tok-st012.prod.surfshark.com` |
| Japan Tokyo st013 | `jp-tok-st013.prod.surfshark.com` |
| Kazakhstan | `kz-ura.prod.surfshark.com` |
| Korea | `kr-seo.prod.surfshark.com` |
| Latvia | `lv-rig.prod.surfshark.com` |
| Luxembourg | `lu-ste.prod.surfshark.com` |
| Malaysia | `my-kul.prod.surfshark.com` |
| Mexico City Mexico | `mx-mex.prod.surfshark.com` |
| Moldova | `md-chi.prod.surfshark.com` |
| Netherlands Amsterdam | `nl-ams.prod.surfshark.com` |
| Netherlands Amsterdam mp001 | `nl-ams-mp001.prod.surfshark.com` |
| Netherlands Amsterdam st001 | `nl-ams-st001.prod.surfshark.com` |
| Netherlands US | `nl-us.prod.surfshark.com` |
| New Zealand | `nz-akl.prod.surfshark.com` |
| Nigeria | `ng-lag.prod.surfshark.com` |
| North Macedonia | `mk-skp.prod.surfshark.com` |
| Norway | `no-osl.prod.surfshark.com` |
| Paraguay | `py-asu.prod.surfshark.com` |
| Philippines | `ph-mnl.prod.surfshark.com` |
| Poland Gdansk | `pl-gdn.prod.surfshark.com` |
| Poland Warsaw | `pl-waw.prod.surfshark.com` |
| Portugal Lisbon | `pt-lis.prod.surfshark.com` |
| Portugal Porto | `pt-opo.prod.surfshark.com` |
| Romania | `ro-buc.prod.surfshark.com` |
| Russia Moscow | `ru-mos.prod.surfshark.com` |
| Serbia | `rs-beg.prod.surfshark.com` |
| Singapore | `sg-sng.prod.surfshark.com` |
| Singapore Hong Kong | `sg-hk.prod.surfshark.com` |
| Singapore Netherlands | `sg-nl.prod.surfshark.com` |
| Singapore in | `sg-in.prod.surfshark.com` |
| Singapore mp001 | `sg-sng-mp001.prod.surfshark.com` |
| Singapore st001 | `sg-sng-st001.prod.surfshark.com` |
| Singapore st002 | `sg-sng-st002.prod.surfshark.com` |
| Singapore st003 | `sg-sng-st003.prod.surfshark.com` |
| Singapore st004 | `sg-sng-st004.prod.surfshark.com` |
| Slovekia | `sk-bts.prod.surfshark.com` |
| Slovenia | `si-lju.prod.surfshark.com` |
| South Africa | `za-jnb.prod.surfshark.com` |
| Spain Barcelona | `es-bcn.prod.surfshark.com` |
| Spain Madrid | `es-mad.prod.surfshark.com` |
| Spain Valencia | `es-vlc.prod.surfshark.com` |
| Sweden | `se-sto.prod.surfshark.com` |
| Switzerland | `ch-zur.prod.surfshark.com` |
| Taiwan | `tw-tai.prod.surfshark.com` |
| Thailand | `th-bkk.prod.surfshark.com` |
| Turkey Istanbul | `tr-ist.prod.surfshark.com` |
| UK France | `uk-fr.prod.surfshark.com` |
| UK Germany | `uk-de.prod.surfshark.com` |
| UK Glasgow | `uk-gla.prod.surfshark.com` |
| UK London | `uk-lon.prod.surfshark.com` |
| UK London mp001 | `uk-lon-mp001.prod.surfshark.com` |
| UK London st001 | `uk-lon-st001.prod.surfshark.com` |
| UK London st002 | `uk-lon-st002.prod.surfshark.com` |
| UK London st003 | `uk-lon-st003.prod.surfshark.com` |
| UK London st004 | `uk-lon-st004.prod.surfshark.com` |
| UK London st005 | `uk-lon-st005.prod.surfshark.com` |
| UK Manchester | `uk-man.prod.surfshark.com` |
| US Atlanta | `us-atl.prod.surfshark.com` |
| US Bend | `us-bdn.prod.surfshark.com` |
| US Boston | `us-bos.prod.surfshark.com` |
| US Buffalo | `us-buf.prod.surfshark.com` |
| US Charlotte | `us-clt.prod.surfshark.com` |
| US Chicago | `us-chi.prod.surfshark.com` |
| US Dallas | `us-dal.prod.surfshark.com` |
| US Denver | `us-den.prod.surfshark.com` |
| US Gahanna | `us-dtw.prod.surfshark.com` |
| US Houston | `us-hou.prod.surfshark.com` |
| US Kansas City | `us-kan.prod.surfshark.com` |
| US Las Vegas | `us-las.prod.surfshark.com` |
| US Latham | `us-ltm.prod.surfshark.com` |
| US Los Angeles | `us-lax.prod.surfshark.com` |
| US Maryland | `us-mnz.prod.surfshark.com` |
| US Miami | `us-mia.prod.surfshark.com` |
| US New York City | `us-nyc.prod.surfshark.com` |
| US New York City mp001 | `us-nyc-mp001.prod.surfshark.com` |
| US New York City st001 | `us-nyc-st001.prod.surfshark.com` |
| US New York City st002 | `us-nyc-st002.prod.surfshark.com` |
| US New York City st003 | `us-nyc-st003.prod.surfshark.com` |
| US New York City st004 | `us-nyc-st004.prod.surfshark.com` |
| US New York City st005 | `us-nyc-st005.prod.surfshark.com` |
| US Orlando | `us-orl.prod.surfshark.com` |
| US Phoenix | `us-phx.prod.surfshark.com` |
| US Saint Louis | `us-stl.prod.surfshark.com` |
| US Salt Lake City | `us-slc.prod.surfshark.com` |
| US San Francisco | `us-sfo.prod.surfshark.com` |
| US San Francisco mp001 | `us-sfo-mp001.prod.surfshark.com` |
| US Seatle | `us-sea.prod.surfshark.com` |
| US Tampa | `us-tpa.prod.surfshark.com` |
| Ukraine | `ua-iev.prod.surfshark.com` |
| United Arab Emirates | `ae-dub.prod.surfshark.com` |
| Vietnam | `vn-hcm.prod.surfshark.com` |
