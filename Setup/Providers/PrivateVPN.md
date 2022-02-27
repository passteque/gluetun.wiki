## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=privatevpn \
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
      - VPN_SERVICE_PROVIDER=privatevpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=privatevpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)
- `VPN_ENDPOINT_PORT`: Custom OpenVPN server endpoint port to use

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | City | Hostname |
| --- | --- | --- |
| Argentina | BuenosAires | `ar-bue.pvdata.host` |
| Australia | Melbourne | `au-mel.pvdata.host` |
| Australia | Sydney1 | `au-syd.pvdata.host` |
| Austria | Wien | `at-wie.pvdata.host` |
| Belgium | Brussels | `be-bru.pvdata.host` |
| Brazil | SaoPaulo | `br-sao.pvdata.host` |
| Bulgaria | Sofia | `bg-sof.pvdata.host` |
| Canada | Montreal | `ca-mon.pvdata.host` |
| Canada | Toronto1 | `ca-tor.pvdata.host` |
| Canada | Vancouver | `ca-van.pvdata.host` |
| Chile | Santiago | `cl-san.pvdata.host` |
| Colombia | Bogota | `co-bog.pvdata.host` |
| Costa Rica | SanJose | `cr-san.pvdata.host` |
| Croatia | Zagreb | `hr-zag.pvdata.host` |
| Cyprus | Nicosia | `cy-nic.pvdata.host` |
| Czech Republic | Prague | `cz-pra.pvdata.host` |
| Denmark | Copenhagen | `dk-cop.pvdata.host` |
| France | Paris1 | `fr-par.pvdata.host` |
| Germany | Frankfurt1 | `de-fra.pvdata.host` |
| Germany | Nuremberg | `de-nur.pvdata.host` |
| Hong Kong | HongKong | `hk-hon.pvdata.host` |
| Indonesia | Jakarta | `id-jak.pvdata.host` |
| Ireland | Dublin | `ie-dub.pvdata.host` |
| Italy | Milan | `it-mil.pvdata.host` |
| Japan | Tokyo1 | `jp-tok.pvdata.host` |
| Korea | Seoul | `kr-seo.pvdata.host` |
| Latvia | Riga | `lv-rig.pvdata.host` |
| Lithuania | Siauliai | `lt-sia.pvdata.host` |
| Luxembourg | Steinsel | `lu-ste.pvdata.host` |
| Malaysia | KualaLumpur | `my-kua.pvdata.host` |
| Malta | Qormi | `mt-qor.pvdata.host` |
| Mexico | MexicoCity | `mx-mex.pvdata.host` |
| Moldova | Chisinau | `md-chi.pvdata.host` |
| Netherlands | Amsterdam1 | `nl-ams.pvdata.host` |
| New Zealand | Auckland | `nz-auc.pvdata.host` |
| Norway | Oslo | `no-osl.pvdata.host` |
| Panama | PanamaCity | `pa-pan.pvdata.host` |
| Peru | Lima | `pe-lim.pvdata.host` |
| Philippines | Manila | `ph-man.pvdata.host` |
| Poland | Torun | `pl-tor.pvdata.host` |
| Portugal | Lisbon | `pt-lis.pvdata.host` |
| Romania | Bukarest | `ro-buk.pvdata.host` |
| Russian Federation | Krasnoyarsk | `ru-kra.pvdata.host` |
| Russian Federation | Moscow | `ru-mos.pvdata.host` |
| Russian Federation | StPetersburg | `ru-pet.pvdata.host` |
| Serbia | Belgrade | `rs-bel.pvdata.host` |
| Singapore | Singapore | `sg-sin.pvdata.host` |
| Slovakia | Bratislava | `sk-bra.pvdata.host` |
| South Africa | Johannesburg | `us-nyc.pvdata.host` |
| South Africa | Johannesburg | `za-joh.pvdata.host` |
| Spain | Madrid | `es-mad.pvdata.host` |
| Sweden | Gothenburg | `se-got.pvdata.host` |
| Sweden | Kista | `se-kis.pvdata.host` |
| Sweden | Stockholm | `se-sto.pvdata.host` |
| Taiwan | Taipei | `tw-tai.pvdata.host` |
| Thailand | Bangkok | `th-ban.pvdata.host` |
| Turkey | Istanbul | `tr-ist.pvdata.host` |
| Ukraine | Kiev | `ua-kie.pvdata.host` |
| Ukraine | Nikolaev | `ua-nik.pvdata.host` |
| United Arab Emirates | Dubai | `ae-dub.pvdata.host` |
| United Kingdom | London1 | `uk-lon.pvdata.host` |
| United Kingdom | London2 | `uk-lon2.pvdata.host` |
| United Kingdom | London7 | `uk-lon7.pvdata.host` |
| United Kingdom | Manchester | `uk-man.pvdata.host` |
| United States | Atlanta | `us-atl.pvdata.host` |
| United States | Buffalo | `us-buf.pvdata.host` |
| United States | Chicago1 | `us-chi.pvdata.host` |
| United States | Dallas | `us-dal.pvdata.host` |
| United States | LasVegas | `us-las.pvdata.host` |
| United States | LosAngeles | `us-los.pvdata.host` |
| United States | Miami | `us-mia.pvdata.host` |
| United States | Phoenix | `us-pho.pvdata.host` |
| Vietnam | HoChiMinhCity | `vn-hoc.pvdata.host` |
