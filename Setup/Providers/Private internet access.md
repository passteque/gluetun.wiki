## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP="private internet access" \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-v gluetun:/gluetun \
-e REGION=Netherlands qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    volumes:
      - gluetun:/gluetun
    environment:
      - VPNSP=private internet access
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - REGION=Netherlands
```

## Required environment variables

- `VPNSP=private internet access`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `REGION`: Comma separated list of [regions](#Servers)
- `SERVER_NAME`: Comma separated list of [server names](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)
- `PIA_ENCRYPTION`: Encryption preset, defaulting to `strong`, which can be set to `normal`, `strong` or `none`. ⚠️ `none` disables the `cipher` and `auth` OpenVPN options.
- `OPENVPN_PORT`: Custom OpenVPN server endpoint port
- `PORT_FORWARDING`: defaults to `off` and can be set to `on`to enable port forwarding on the VPN server
- `PORT_FORWARDING_STATUS_FILE`: File path to write the forwarded port number to. It defaults to `/tmp/gluetun/forwarded_port`.

## VPN server port forwarding

⚠️ port forwarding with PIA is not really working for some reason. This is not a gluetun issue, but a PIA one. It seems to only work for port forwarding for torrenting applications, not sure why, maybe they run deep packet inspection on the forwarded port.

When `PORT_FORWARDING=on`, a port will be forwarded on the VPN server side and written to the file specified by `PORT_FORWARDING_STATUS_FILE=/tmp/gluetun/forwarded_port`.

It can be useful to mount this file as a volume to read it from other containers, for example to configure a torrenting client.

You will keep the same forwarded port for 60 days as long as you bind mount the `/gluetun` directory.

You can also use the [HTTP control server](HTTP-Control-server#OpenVPN) to get the port forwarded.

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Region | Hostname | Server name | TCP | UDP | Port forwarding available |
| --- | --- | --- | --- | --- | --- |
| AU Melbourne | `aus-melbourne.privacy.network` | `melbourne402` | [x] | [x] | [x] |
| AU Melbourne | `aus-melbourne.privacy.network` | `melbourne403` | [x] | [x] | [x] |
| AU Melbourne | `aus-melbourne.privacy.network` | `melbourne405` | [x] | [x] | [x] |
| AU Melbourne | `aus-melbourne.privacy.network` | `melbourne410` | [x] | [x] | [x] |
| AU Melbourne | `aus-melbourne.privacy.network` | `melbourne414` | [x] | [x] | [x] |
| AU Perth | `aus-perth.privacy.network` | `perth403` | [x] | [x] | [x] |
| AU Perth | `aus-perth.privacy.network` | `perth404` | [x] | [x] | [x] |
| AU Perth | `aus-perth.privacy.network` | `perth405` | [x] | [x] | [x] |
| AU Sydney | `au-sydney.privacy.network` | `sydney406` | [x] | [x] | [x] |
| AU Sydney | `au-sydney.privacy.network` | `sydney409` | [x] | [x] | [x] |
| AU Sydney | `au-sydney.privacy.network` | `sydney413` | [x] | [x] | [x] |
| AU Sydney | `au-sydney.privacy.network` | `sydney414` | [x] | [x] | [x] |
| AU Sydney | `au-sydney.privacy.network` | `sydney415` | [x] | [x] | [x] |
| Albania | `al.privacy.network` | `tirana401` | [x] | [x] | [x] |
| Albania | `al.privacy.network` | `tirana402` | [x] | [x] | [x] |
| Albania | `al.privacy.network` | `tirana403` | [x] | [x] | [x] |
| Albania | `al.privacy.network` | `tirana404` | [x] | [x] | [x] |
| Algeria | `dz.privacy.network` | `algiers403` | [x] | [x] | [x] |
| Algeria | `dz.privacy.network` | `algiers404` | [x] | [x] | [x] |
| Andorra | `ad.privacy.network` | `andorra403` | [x] | [x] | [x] |
| Andorra | `ad.privacy.network` | `andorra404` | [x] | [x] | [x] |
| Andorra | `ad.privacy.network` | `andorra405` | [x] | [x] | [x] |
| Argentina | `ar.privacy.network` | `buenosaires401` | [x] | [x] | [x] |
| Argentina | `ar.privacy.network` | `buenosaires402` | [x] | [x] | [x] |
| Armenia | `yerevan.privacy.network` | `armenia403` | [x] | [x] | [x] |
| Austria | `austria.privacy.network` | `vienna402` | [x] | [x] | [x] |
| Austria | `austria.privacy.network` | `vienna403` | [x] | [x] | [x] |
| Bahamas | `bahamas.privacy.network` | `bahamas403` | [x] | [x] | [x] |
| Bahamas | `bahamas.privacy.network` | `bahamas404` | [x] | [x] | [x] |
| Bahamas | `bahamas.privacy.network` | `bahamas405` | [x] | [x] | [x] |
| Bahamas | `bahamas.privacy.network` | `bahamas406` | [x] | [x] | [x] |
| Bangladesh | `bangladesh.privacy.network` | `bangladesh403` | [x] | [x] | [x] |
| Belgium | `brussels.privacy.network` | `brussels401` | [x] | [x] | [x] |
| Belgium | `brussels.privacy.network` | `brussels405` | [x] | [x] | [x] |
| Belgium | `brussels.privacy.network` | `brussels408` | [x] | [x] | [x] |
| Belgium | `brussels.privacy.network` | `brussels413` | [x] | [x] | [x] |
| Belgium | `brussels.privacy.network` | `brussels415` | [x] | [x] | [x] |
| Bosnia and Herzegovina | `ba.privacy.network` | `sarajevo402` | [x] | [x] | [x] |
| Brazil | `br.privacy.network` | `saopaolo401` | [x] | [x] | [x] |
| Brazil | `br.privacy.network` | `saopaolo402` | [x] | [x] | [x] |
| Brazil | `br.privacy.network` | `saopaolo403` | [x] | [x] | [x] |
| Brazil | `br.privacy.network` | `saopaolo404` | [x] | [x] | [x] |
| Bulgaria | `sofia.privacy.network` | `sofia402` | [x] | [x] | [x] |
| Bulgaria | `sofia.privacy.network` | `sofia403` | [x] | [x] | [x] |
| CA Montreal | `ca-montreal.privacy.network` | `montreal402` | [x] | [x] | [x] |
| CA Montreal | `ca-montreal.privacy.network` | `montreal403` | [x] | [x] | [x] |
| CA Montreal | `ca-montreal.privacy.network` | `montreal404` | [x] | [x] | [x] |
| CA Montreal | `ca-montreal.privacy.network` | `montreal409` | [x] | [x] | [x] |
| CA Montreal | `ca-montreal.privacy.network` | `montreal410` | [x] | [x] | [x] |
| CA Ontario | `ca-ontario.privacy.network` | `ontario401` | [x] | [x] | [x] |
| CA Ontario | `ca-ontario.privacy.network` | `ontario402` | [x] | [x] | [x] |
| CA Ontario | `ca-ontario.privacy.network` | `ontario407` | [x] | [x] | [x] |
| CA Ontario | `ca-ontario.privacy.network` | `ontario408` | [x] | [x] | [x] |
| CA Ontario | `ca-ontario.privacy.network` | `ontario409` | [x] | [x] | [x] |
| CA Toronto | `ca-toronto.privacy.network` | `toronto414` | [x] | [x] | [x] |
| CA Toronto | `ca-toronto.privacy.network` | `toronto416` | [x] | [x] | [x] |
| CA Toronto | `ca-toronto.privacy.network` | `toronto418` | [x] | [x] | [x] |
| CA Toronto | `ca-toronto.privacy.network` | `toronto421` | [x] | [x] | [x] |
| CA Toronto | `ca-toronto.privacy.network` | `toronto423` | [x] | [x] | [x] |
| CA Vancouver | `ca-vancouver.privacy.network` | `vancouver401` | [x] | [x] | [x] |
| CA Vancouver | `ca-vancouver.privacy.network` | `vancouver405` | [x] | [x] | [x] |
| CA Vancouver | `ca-vancouver.privacy.network` | `vancouver407` | [x] | [x] | [x] |
| CA Vancouver | `ca-vancouver.privacy.network` | `vancouver408` | [x] | [x] | [x] |
| CA Vancouver | `ca-vancouver.privacy.network` | `vancouver409` | [x] | [x] | [x] |
| Cambodia | `cambodia.privacy.network` | `cambodia401` | [x] | [x] | [x] |
| Cambodia | `cambodia.privacy.network` | `cambodia402` | [x] | [x] | [x] |
| China | `china.privacy.network` | `china404` | [x] | [x] | [x] |
| Croatia | `zagreb.privacy.network` | `zagreb402` | [x] | [x] | [x] |
| Cyprus | `cyprus.privacy.network` | `cyprus403` | [x] | [x] | [x] |
| Czech Republic | `czech.privacy.network` | `prague401` | [x] | [x] | [x] |
| Czech Republic | `czech.privacy.network` | `prague402` | [x] | [x] | [x] |
| DE Berlin | `de-berlin.privacy.network` | `berlin417` | [x] | [x] | [x] |
| DE Berlin | `de-berlin.privacy.network` | `berlin419` | [x] | [x] | [x] |
| DE Berlin | `de-berlin.privacy.network` | `berlin420` | [x] | [x] | [x] |
| DE Berlin | `de-berlin.privacy.network` | `berlin421` | [x] | [x] | [x] |
| DE Berlin | `de-berlin.privacy.network` | `berlin422` | [x] | [x] | [x] |
| DE Frankfurt | `de-frankfurt.privacy.network` | `frankfurt405` | [x] | [x] | [x] |
| DE Frankfurt | `de-frankfurt.privacy.network` | `frankfurt406` | [x] | [x] | [x] |
| DE Frankfurt | `de-frankfurt.privacy.network` | `frankfurt407` | [x] | [x] | [x] |
| DE Frankfurt | `de-frankfurt.privacy.network` | `frankfurt408` | [x] | [x] | [x] |
| DE Frankfurt | `de-frankfurt.privacy.network` | `frankfurt410` | [x] | [x] | [x] |
| Denmark | `denmark.privacy.network` | `copenhagen402` | [x] | [x] | [x] |
| Denmark | `denmark.privacy.network` | `copenhagen403` | [x] | [x] | [x] |
| Denmark | `denmark.privacy.network` | `copenhagen404` | [x] | [x] | [x] |
| Denmark | `denmark.privacy.network` | `copenhagen405` | [x] | [x] | [x] |
| Egypt | `egypt.privacy.network` | `cairo401` | [x] | [x] | [x] |
| Egypt | `egypt.privacy.network` | `cairo402` | [x] | [x] | [x] |
| Estonia | `ee.privacy.network` | `talinn401` | [x] | [x] | [x] |
| Estonia | `ee.privacy.network` | `talinn402` | [x] | [x] | [x] |
| Finland | `fi.privacy.network` | `helsinki401` | [x] | [x] | [x] |
| Finland | `fi.privacy.network` | `helsinki402` | [x] | [x] | [x] |
| Finland | `fi.privacy.network` | `helsinki404` | [x] | [x] | [x] |
| France | `france.privacy.network` | `paris402` | [x] | [x] | [x] |
| France | `france.privacy.network` | `paris410` | [x] | [x] | [x] |
| France | `france.privacy.network` | `paris411` | [x] | [x] | [x] |
| France | `france.privacy.network` | `paris412` | [x] | [x] | [x] |
| Georgia | `georgia.privacy.network` | `georgia403` | [x] | [x] | [x] |
| Greece | `gr.privacy.network` | `athens401` | [x] | [x] | [x] |
| Greece | `gr.privacy.network` | `athens402` | [x] | [x] | [x] |
| Greenland | `greenland.privacy.network` | `greenland403` | [x] | [x] | [x] |
| Greenland | `greenland.privacy.network` | `greenland404` | [x] | [x] | [x] |
| Greenland | `greenland.privacy.network` | `greenland405` | [x] | [x] | [x] |
| Greenland | `greenland.privacy.network` | `greenland406` | [x] | [x] | [x] |
| Hong Kong | `hk.privacy.network` | `china403` | [x] | [x] | [x] |
| Hong Kong | `hk.privacy.network` | `hongkong402` | [x] | [x] | [x] |
| Hungary | `hungary.privacy.network` | `budapest401` | [x] | [x] | [x] |
| Hungary | `hungary.privacy.network` | `budapest402` | [x] | [x] | [x] |
| Iceland | `is.privacy.network` | `reykjavik404` | [x] | [x] | [x] |
| India | `in.privacy.network` | `mumbai401` | [x] | [x] | [x] |
| India | `in.privacy.network` | `mumbai402` | [x] | [x] | [x] |
| India | `in.privacy.network` | `mumbai403` | [x] | [x] | [x] |
| India | `in.privacy.network` | `mumbai407` | [x] | [x] | [x] |
| Ireland | `ireland.privacy.network` | `dublin403` | [x] | [x] | [x] |
| Ireland | `ireland.privacy.network` | `dublin405` | [x] | [x] | [x] |
| Ireland | `ireland.privacy.network` | `dublin406` | [x] | [x] | [x] |
| Ireland | `ireland.privacy.network` | `dublin407` | [x] | [x] | [x] |
| Ireland | `ireland.privacy.network` | `dublin411` | [x] | [x] | [x] |
| Isle of Man | `man.privacy.network` | `douglas403` | [x] | [x] | [x] |
| Israel | `israel.privacy.network` | `jerusalem402` | [x] | [x] | [x] |
| Israel | `israel.privacy.network` | `jerusalem403` | [x] | [x] | [x] |
| Israel | `israel.privacy.network` | `jerusalem404` | [x] | [x] | [x] |
| Israel | `israel.privacy.network` | `jerusalem405` | [x] | [x] | [x] |
| Israel | `israel.privacy.network` | `jerusalem407` | [x] | [x] | [x] |
| Italy | `italy.privacy.network` | `milano402` | [x] | [x] | [x] |
| Italy | `italy.privacy.network` | `milano403` | [x] | [x] | [x] |
| Italy | `italy.privacy.network` | `milano404` | [x] | [x] | [x] |
| JP Streaming Optimized | `japan-2.privacy.network` | `tokyo410` | [x] | [x] | [x] |
| JP Tokyo | `japan.privacy.network` | `tokyo401` | [x] | [x] | [x] |
| JP Tokyo | `japan.privacy.network` | `tokyo402` | [x] | [x] | [x] |
| JP Tokyo | `japan.privacy.network` | `tokyo403` | [x] | [x] | [x] |
| Kazakhstan | `kazakhstan.privacy.network` | `kazakhstan403` | [x] | [x] | [x] |
| Latvia | `lv.privacy.network` | `riga401` | [x] | [x] | [x] |
| Latvia | `lv.privacy.network` | `riga402` | [x] | [x] | [x] |
| Latvia | `lv.privacy.network` | `riga403` | [x] | [x] | [x] |
| Liechtenstein | `liechtenstein.privacy.network` | `liechtenstein403` | [x] | [x] | [x] |
| Lithuania | `lt.privacy.network` | `vilnius401` | [x] | [x] | [x] |
| Lithuania | `lt.privacy.network` | `vilnius402` | [x] | [x] | [x] |
| Lithuania | `lt.privacy.network` | `vilnius403` | [x] | [x] | [x] |
| Luxembourg | `lu.privacy.network` | `luxembourg404` | [x] | [x] | [x] |
| Luxembourg | `lu.privacy.network` | `luxembourg405` | [x] | [x] | [x] |
| Luxembourg | `lu.privacy.network` | `luxembourg406` | [x] | [x] | [x] |
| Luxembourg | `lu.privacy.network` | `luxembourg407` | [x] | [x] | [x] |
| Macao | `macau.privacy.network` | `macau403` | [x] | [x] | [x] |
| Macedonia | `mk.privacy.network` | `macedonia401` | [x] | [x] | [x] |
| Macedonia | `mk.privacy.network` | `macedonia402` | [x] | [x] | [x] |
| Malta | `malta.privacy.network` | `malta403` | [x] | [x] | [x] |
| Mexico | `mexico.privacy.network` | `mexico403` | [x] | [x] | [x] |
| Mexico | `mexico.privacy.network` | `mexico406` | [x] | [x] | [x] |
| Mexico | `mexico.privacy.network` | `mexico409` | [x] | [x] | [x] |
| Mexico | `mexico.privacy.network` | `mexico411` | [x] | [x] | [x] |
| Mexico | `mexico.privacy.network` | `mexico412` | [x] | [x] | [x] |
| Moldova | `md.privacy.network` | `chisinau401` | [x] | [x] | [x] |
| Moldova | `md.privacy.network` | `chisinau402` | [x] | [x] | [x] |
| Monaco | `monaco.privacy.network` | `monaco403` | [x] | [x] | [x] |
| Mongolia | `mongolia.privacy.network` | `mongolia403` | [x] | [x] | [x] |
| Mongolia | `mongolia.privacy.network` | `mongolia404` | [x] | [x] | [x] |
| Montenegro | `montenegro.privacy.network` | `montenegro403` | [x] | [x] | [x] |
| Morocco | `morocco.privacy.network` | `morocco403` | [x] | [x] | [x] |
| Netherlands | `nl-amsterdam.privacy.network` | `amsterdam424` | [x] | [x] | [x] |
| Netherlands | `nl-amsterdam.privacy.network` | `amsterdam427` | [x] | [x] | [x] |
| Netherlands | `nl-amsterdam.privacy.network` | `amsterdam431` | [x] | [x] | [x] |
| Netherlands | `nl-amsterdam.privacy.network` | `amsterdam432` | [x] | [x] | [x] |
| Netherlands | `nl-amsterdam.privacy.network` | `amsterdam434` | [x] | [x] | [x] |
| New Zealand | `nz.privacy.network` | `newzealand403` | [x] | [x] | [x] |
| New Zealand | `nz.privacy.network` | `newzealand404` | [x] | [x] | [x] |
| New Zealand | `nz.privacy.network` | `newzealand405` | [x] | [x] | [x] |
| Nigeria | `nigeria.privacy.network` | `nigeria404` | [x] | [x] | [x] |
| Norway | `no.privacy.network` | `oslo401` | [x] | [x] | [x] |
| Norway | `no.privacy.network` | `oslo402` | [x] | [x] | [x] |
| Norway | `no.privacy.network` | `oslo403` | [x] | [x] | [x] |
| Norway | `no.privacy.network` | `oslo404` | [x] | [x] | [x] |
| Panama | `panama.privacy.network` | `panama403` | [x] | [x] | [x] |
| Panama | `panama.privacy.network` | `panama404` | [x] | [x] | [x] |
| Panama | `panama.privacy.network` | `panama405` | [x] | [x] | [x] |
| Philippines | `philippines.privacy.network` | `philippines401` | [x] | [x] | [x] |
| Philippines | `philippines.privacy.network` | `philippines402` | [x] | [x] | [x] |
| Poland | `poland.privacy.network` | `warsaw401` | [x] | [x] | [x] |
| Poland | `poland.privacy.network` | `warsaw402` | [x] | [x] | [x] |
| Poland | `poland.privacy.network` | `warsaw406` | [x] | [x] | [x] |
| Poland | `poland.privacy.network` | `warsaw409` | [x] | [x] | [x] |
| Poland | `poland.privacy.network` | `warsaw410` | [x] | [x] | [x] |
| Portugal | `pt.privacy.network` | `lisbon401` | [x] | [x] | [x] |
| Portugal | `pt.privacy.network` | `lisbon402` | [x] | [x] | [x] |
| Portugal | `pt.privacy.network` | `lisbon403` | [x] | [x] | [x] |
| Portugal | `pt.privacy.network` | `lisbon404` | [x] | [x] | [x] |
| Qatar | `qatar.privacy.network` | `qatar403` | [x] | [x] | [x] |
| Romania | `ro.privacy.network` | `romania406` | [x] | [x] | [x] |
| Romania | `ro.privacy.network` | `romania407` | [x] | [x] | [x] |
| Romania | `ro.privacy.network` | `romania409` | [x] | [x] | [x] |
| Saudi Arabia | `saudiarabia.privacy.network` | `saudiarabia403` | [x] | [x] | [x] |
| Serbia | `rs.privacy.network` | `belgrade401` | [x] | [x] | [x] |
| Serbia | `rs.privacy.network` | `belgrade402` | [x] | [x] | [x] |
| Singapore | `sg.privacy.network` | `singapore401` | [x] | [x] | [x] |
| Singapore | `sg.privacy.network` | `singapore402` | [x] | [x] | [x] |
| Singapore | `sg.privacy.network` | `singapore403` | [x] | [x] | [x] |
| Singapore | `sg.privacy.network` | `singapore404` | [x] | [x] | [x] |
| Slovakia | `sk.privacy.network` | `bratislava401` | [x] | [x] | [x] |
| Slovakia | `sk.privacy.network` | `bratislava402` | [x] | [x] | [x] |
| South Africa | `za.privacy.network` | `johannesburg401` | [x] | [x] | [x] |
| South Africa | `za.privacy.network` | `johannesburg402` | [x] | [x] | [x] |
| South Africa | `za.privacy.network` | `johannesburg403` | [x] | [x] | [x] |
| Spain | `spain.privacy.network` | `madrid401` | [x] | [x] | [x] |
| Spain | `spain.privacy.network` | `madrid402` | [x] | [x] | [x] |
| Spain | `spain.privacy.network` | `madrid403` | [x] | [x] | [x] |
| Spain | `spain.privacy.network` | `madrid404` | [x] | [x] | [x] |
| Sri Lanka | `srilanka.privacy.network` | `srilanka403` | [x] | [x] | [x] |
| Sweden | `sweden.privacy.network` | `stockholm401` | [x] | [x] | [x] |
| Sweden | `sweden.privacy.network` | `stockholm402` | [x] | [x] | [x] |
| Sweden | `sweden.privacy.network` | `stockholm403` | [x] | [x] | [x] |
| Sweden | `sweden.privacy.network` | `stockholm404` | [x] | [x] | [x] |
| Sweden | `sweden.privacy.network` | `stockholm405` | [x] | [x] | [x] |
| Switzerland | `swiss.privacy.network` | `zurich403` | [x] | [x] | [x] |
| Switzerland | `swiss.privacy.network` | `zurich404` | [x] | [x] | [x] |
| Switzerland | `swiss.privacy.network` | `zurich405` | [x] | [x] | [x] |
| Switzerland | `swiss.privacy.network` | `zurich406` | [x] | [x] | [x] |
| Switzerland | `swiss.privacy.network` | `zurich408` | [x] | [x] | [x] |
| Taiwan | `taiwan.privacy.network` | `taiwan401` | [x] | [x] | [x] |
| Taiwan | `taiwan.privacy.network` | `taiwan402` | [x] | [x] | [x] |
| Taiwan | `taiwan.privacy.network` | `taiwan403` | [x] | [x] | [x] |
| Turkey | `tr.privacy.network` | `istanbul401` | [x] | [x] | [x] |
| Turkey | `tr.privacy.network` | `istanbul402` | [x] | [x] | [x] |
| UK London | `uk-london.privacy.network` | `london401` | [x] | [x] | [x] |
| UK London | `uk-london.privacy.network` | `london402` | [x] | [x] | [x] |
| UK London | `uk-london.privacy.network` | `london410` | [x] | [x] | [x] |
| UK London | `uk-london.privacy.network` | `london416` | [x] | [x] | [x] |
| UK London | `uk-london.privacy.network` | `london427` | [x] | [x] | [x] |
| UK Manchester | `uk-manchester.privacy.network` | `manchester419` | [x] | [x] | [x] |
| UK Manchester | `uk-manchester.privacy.network` | `manchester420` | [x] | [x] | [x] |
| UK Manchester | `uk-manchester.privacy.network` | `manchester421` | [x] | [x] | [x] |
| UK Manchester | `uk-manchester.privacy.network` | `manchester426` | [x] | [x] | [x] |
| UK Manchester | `uk-manchester.privacy.network` | `manchester427` | [x] | [x] | [x] |
| UK Southampton | `uk-southampton.privacy.network` | `southampton401` | [x] | [x] | [x] |
| UK Southampton | `uk-southampton.privacy.network` | `southampton403` | [x] | [x] | [x] |
| UK Southampton | `uk-southampton.privacy.network` | `southampton404` | [x] | [x] | [x] |
| UK Southampton | `uk-southampton.privacy.network` | `southampton406` | [x] | [x] | [x] |
| UK Southampton | `uk-southampton.privacy.network` | `southampton407` | [x] | [x] | [x] |
| UK Streaming Optimized | `uk-2.privacy.network` | `london425` | [x] | [x] | [x] |
| UK Streaming Optimized | `uk-2.privacy.network` | `london431` | [x] | [x] | [x] |
| UK Streaming Optimized | `uk-2.privacy.network` | `london435` | [x] | [x] | [x] |
| UK Streaming Optimized | `uk-2.privacy.network` | `london441` | [x] | [x] | [x] |
| UK Streaming Optimized | `uk-2.privacy.network` | `southampton409` | [x] | [x] | [x] |
| US Atlanta | `us-atlanta.privacy.network` | `atlanta411` | [x] | [x] | [ ] |
| US Atlanta | `us-atlanta.privacy.network` | `atlanta413` | [x] | [x] | [ ] |
| US Atlanta | `us-atlanta.privacy.network` | `atlanta414` | [x] | [x] | [ ] |
| US Atlanta | `us-atlanta.privacy.network` | `atlanta418` | [x] | [x] | [ ] |
| US Atlanta | `us-atlanta.privacy.network` | `atlanta423` | [x] | [x] | [ ] |
| US California | `us-california.privacy.network` | `losangeles403` | [x] | [x] | [ ] |
| US California | `us-california.privacy.network` | `losangeles404` | [x] | [x] | [ ] |
| US California | `us-california.privacy.network` | `losangeles406` | [x] | [x] | [ ] |
| US California | `us-california.privacy.network` | `losangeles409` | [x] | [x] | [ ] |
| US California | `us-california.privacy.network` | `losangeles420` | [x] | [x] | [ ] |
| US Chicago | `us-chicago.privacy.network` | `chicago409` | [x] | [x] | [ ] |
| US Chicago | `us-chicago.privacy.network` | `chicago411` | [x] | [x] | [ ] |
| US Chicago | `us-chicago.privacy.network` | `chicago413` | [x] | [x] | [ ] |
| US Chicago | `us-chicago.privacy.network` | `chicago417` | [x] | [x] | [ ] |
| US Chicago | `us-chicago.privacy.network` | `chicago419` | [x] | [x] | [ ] |
| US Denver | `us-denver.privacy.network` | `denver403` | [x] | [x] | [ ] |
| US Denver | `us-denver.privacy.network` | `denver405` | [x] | [x] | [ ] |
| US Denver | `us-denver.privacy.network` | `denver407` | [x] | [x] | [ ] |
| US Denver | `us-denver.privacy.network` | `denver409` | [x] | [x] | [ ] |
| US Denver | `us-denver.privacy.network` | `denver411` | [x] | [x] | [ ] |
| US East | `us-newjersey.privacy.network` | `newjersey401` | [x] | [x] | [ ] |
| US East | `us-newjersey.privacy.network` | `newjersey402` | [x] | [x] | [ ] |
| US East | `us-newjersey.privacy.network` | `newjersey403` | [x] | [x] | [ ] |
| US East | `us-newjersey.privacy.network` | `newjersey409` | [x] | [x] | [ ] |
| US East | `us-newjersey.privacy.network` | `newjersey420` | [x] | [x] | [ ] |
| US Florida | `us-florida.privacy.network` | `miami405` | [x] | [x] | [ ] |
| US Florida | `us-florida.privacy.network` | `miami409` | [x] | [x] | [ ] |
| US Florida | `us-florida.privacy.network` | `miami413` | [x] | [x] | [ ] |
| US Florida | `us-florida.privacy.network` | `miami414` | [x] | [x] | [ ] |
| US Florida | `us-florida.privacy.network` | `miami415` | [x] | [x] | [ ] |
| US Houston | `us-houston.privacy.network` | `houston421` | [x] | [x] | [ ] |
| US Houston | `us-houston.privacy.network` | `houston424` | [x] | [x] | [ ] |
| US Houston | `us-houston.privacy.network` | `houston425` | [x] | [x] | [ ] |
| US Houston | `us-houston.privacy.network` | `houston428` | [x] | [x] | [ ] |
| US Houston | `us-houston.privacy.network` | `houston429` | [x] | [x] | [ ] |
| US Las Vegas | `us-lasvegas.privacy.network` | `lasvegas401` | [x] | [x] | [ ] |
| US Las Vegas | `us-lasvegas.privacy.network` | `lasvegas405` | [x] | [x] | [ ] |
| US Las Vegas | `us-lasvegas.privacy.network` | `lasvegas425` | [x] | [x] | [ ] |
| US Las Vegas | `us-lasvegas.privacy.network` | `lasvegas426` | [x] | [x] | [ ] |
| US Las Vegas | `us-lasvegas.privacy.network` | `lasvegas427` | [x] | [x] | [ ] |
| US New York | `us-newyorkcity.privacy.network` | `newyork401` | [x] | [x] | [ ] |
| US New York | `us-newyorkcity.privacy.network` | `newyork407` | [x] | [x] | [ ] |
| US New York | `us-newyorkcity.privacy.network` | `newyork410` | [x] | [x] | [ ] |
| US New York | `us-newyorkcity.privacy.network` | `newyork413` | [x] | [x] | [ ] |
| US New York | `us-newyorkcity.privacy.network` | `newyork433` | [x] | [x] | [ ] |
| US Seattle | `us-seattle.privacy.network` | `seattle406` | [x] | [x] | [ ] |
| US Seattle | `us-seattle.privacy.network` | `seattle415` | [x] | [x] | [ ] |
| US Seattle | `us-seattle.privacy.network` | `seattle416` | [x] | [x] | [ ] |
| US Seattle | `us-seattle.privacy.network` | `seattle418` | [x] | [x] | [ ] |
| US Seattle | `us-seattle.privacy.network` | `seattle424` | [x] | [x] | [ ] |
| US Silicon Valley | `us-siliconvalley.privacy.network` | `siliconvalley401` | [x] | [x] | [ ] |
| US Silicon Valley | `us-siliconvalley.privacy.network` | `siliconvalley402` | [x] | [x] | [ ] |
| US Silicon Valley | `us-siliconvalley.privacy.network` | `siliconvalley404` | [x] | [x] | [ ] |
| US Silicon Valley | `us-siliconvalley.privacy.network` | `siliconvalley417` | [x] | [x] | [ ] |
| US Silicon Valley | `us-siliconvalley.privacy.network` | `siliconvalley421` | [x] | [x] | [ ] |
| US Texas | `us-texas.privacy.network` | `dallas404` | [x] | [x] | [ ] |
| US Texas | `us-texas.privacy.network` | `dallas405` | [x] | [x] | [ ] |
| US Texas | `us-texas.privacy.network` | `dallas410` | [x] | [x] | [ ] |
| US Texas | `us-texas.privacy.network` | `dallas411` | [x] | [x] | [ ] |
| US Texas | `us-texas.privacy.network` | `dallas415` | [x] | [x] | [ ] |
| US Washington DC | `us-washingtondc.privacy.network` | `washington434` | [x] | [x] | [ ] |
| US Washington DC | `us-washingtondc.privacy.network` | `washington439` | [x] | [x] | [ ] |
| US Washington DC | `us-washingtondc.privacy.network` | `washington442` | [x] | [x] | [ ] |
| US Washington DC | `us-washingtondc.privacy.network` | `washington444` | [x] | [x] | [ ] |
| US Washington DC | `us-washingtondc.privacy.network` | `washington451` | [x] | [x] | [ ] |
| US West | `us3.privacy.network` | `phoenix406` | [x] | [x] | [ ] |
| US West | `us3.privacy.network` | `phoenix407` | [x] | [x] | [ ] |
| US West | `us3.privacy.network` | `phoenix412` | [x] | [x] | [ ] |
| US West | `us3.privacy.network` | `phoenix414` | [x] | [x] | [ ] |
| US West | `us3.privacy.network` | `phoenix415` | [x] | [x] | [ ] |
| Ukraine | `ua.privacy.network` | `kiev401` | [x] | [x] | [x] |
| Ukraine | `ua.privacy.network` | `kiev402` | [x] | [x] | [x] |
| Ukraine | `ua.privacy.network` | `kiev403` | [x] | [x] | [x] |
| Ukraine | `ua.privacy.network` | `kiev404` | [x] | [x] | [x] |
| United Arab Emirates | `ae.privacy.network` | `dubai403` | [x] | [x] | [x] |
| United Arab Emirates | `ae.privacy.network` | `dubai404` | [x] | [x] | [x] |
| Venezuela | `venezuela.privacy.network` | `venezuela403` | [x] | [x] | [x] |
| Venezuela | `venezuela.privacy.network` | `venezuela404` | [x] | [x] | [x] |
| Vietnam | `vietnam.privacy.network` | `vietnam401` | [x] | [x] | [x] |
| Vietnam | `vietnam.privacy.network` | `vietnam402` | [x] | [x] | [x] |
