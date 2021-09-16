## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=privatevpn \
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
      - VPNSP=privatevpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - COUNTRY=Netherlands
```

## Required environment variables

- `VPNSP=privatevpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `COUNTRY`: Comma separated list of [countries](#Servers)
- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | City | Hostname |
| --- | --- | --- |
| Argentina | Buenos Aires | ar-bue.pvdata.host |
| Australia | Melbourne | au-mel.pvdata.host |
| Australia | Sydney | au-syd.pvdata.host |
| Austria | Wien | at-wie.pvdata.host |
| Belgium | Brussels | be-bru.pvdata.host |
| Brazil | Sao Paulo | br-sao.pvdata.host |
| Bulgaria | Sofia | bg-sof.pvdata.host |
| Canada | Montreal | ca-mon.pvdata.host |
| Canada | Toronto | ca-tor.pvdata.host |
| Canada | Vancouver | ca-van.pvdata.host |
| Chile | Santiago | cl-san.pvdata.host |
| Costa Rica | San Jose | cr-san.pvdata.host |
| Croatia | Zagreb | hr-zag.pvdata.host |
| Cyprus | Nicosia | cy-nic.pvdata.host |
| Czech Republic | Prague | cz-pra.pvdata.host |
| Denmark | Copenhagen | dk-cop.pvdata.host |
| France | Paris | fr-par.pvdata.host |
| Germany | Frankfurt | de-fra.pvdata.host |
| Germany | Nuremberg | de-nur.pvdata.host |
| Greece | Athens | gr-ath.pvdata.host |
| Hong Kong | Hong Kong | hk-hon.pvdata.host |
| Hungary | Budapest | hu-bud.pvdata.host |
| Iceland | Reykjavik | is-rey.pvdata.host |
| Indonesia | Jakarta | id-jak.pvdata.host |
| Ireland | Dublin | ie-dub.pvdata.host |
| Isle of Man | Ballasalla | im-bal.pvdata.host |
| Italy | Milan | it-mil.pvdata.host |
| Japan | Tokyo | jp-tok.pvdata.host |
| Korea | Seoul | kr-seo.pvdata.host |
| Latvia | Riga | lv-rig.pvdata.host |
| Lithuania | Siauliai | lt-sia.pvdata.host |
| Luxembourg | Steinsel | lu-ste.pvdata.host |
| Malaysia | Kuala Lumpur | my-kua.pvdata.host |
| Malta | Qormi | mt-qor.pvdata.host |
| Mexico | Mexico City | mx-mex.pvdata.host |
| Moldova | Chisinau | md-chi.pvdata.host |
| Netherlands | Amsterdam | nl-ams.pvdata.host |
| New Zealand | Auckland | nz-auc.pvdata.host |
| Norway | Oslo | no-osl.pvdata.host |
| Panama | Panama City | pa-pan.pvdata.host |
| Peru | Lima | pe-lim.pvdata.host |
| Philippines | Manila | ph-man.pvdata.host |
| Portugal | Lisbon | pt-lis.pvdata.host |
| Romania | Bukarest | ro-buk.pvdata.host |
| Russian Federation | Krasnoyarsk | ru-kra.pvdata.host |
| Russian Federation | Moscow | ru-mos.pvdata.host |
| Russian Federation | St Petersburg | ru-pet.pvdata.host |
| Serbia | Belgrade | rs-bel.pvdata.host |
| Slovakia | Bratislava | sg-sin.pvdata.host |
| Spain | Madrid | es-mad.pvdata.host |
| Sweden | Gothenburg | se-got.pvdata.host |
| Sweden | Kista | se-kis.pvdata.host |
| Sweden | Stockholm | se-sto.pvdata.host |
| Switzerland | Zurich | ch-zur.pvdata.host |
| Taiwan | Taipei | tw-tai.pvdata.host |
| Thailand | Bangkok | th-ban.pvdata.host |
| Turkey | Istanbul | tr-ist.pvdata.host |
| Ukraine | Kiev | ua-kie.pvdata.host |
| Ukraine | Nikolaev | ua-nik.pvdata.host |
| United Arab Emirates | Dubai | ae-dub.pvdata.host |
| United Kingdom | London | uk-lon.pvdata.host |
| United Kingdom | London | uk-lon2.pvdata.host |
| United Kingdom | London | uk-lon7.pvdata.host |
| United Kingdom | Manchester | uk-man.pvdata.host |
| United States | Buffalo | us-buf.pvdata.host |
| United States | Chicago | us-chi.pvdata.host |
| United States | Dallas | us-dal.pvdata.host |
| United States | Las Vegas | us-las.pvdata.host |
| United States | Los Angeles | us-los.pvdata.host |
| United States | Miami | us-mia.pvdata.host |
| United States | New York | us-nyc.pvdata.host |
| United States | Phoenix | us-pho.pvdata.host |
| Vietnam | Ho Chi Minh City | vn-hoc.pvdata.host |
