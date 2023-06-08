## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER="private internet access" \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-v gluetun:/gluetun \
-e SERVER_REGIONS=Netherlands qmcgaw/gluetun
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
      - VPN_SERVICE_PROVIDER=private internet access
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_REGIONS=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=private internet access`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_REGIONS`: Comma separated list of [regions](#servers)
- `SERVER_NAMES`: Comma separated list of [server names](#servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#servers)
- `PRIVATE_INTERNET_ACCESS_OPENVPN_ENCRYPTION_PRESET`: Encryption preset, defaulting to `strong`, which can be set to `normal`, `strong` or `none`. ⚠️ `none` disables the `cipher` and `auth` OpenVPN options.
- `VPN_ENDPOINT_PORT`: Custom OpenVPN server endpoint port
- `PRIVATE_INTERNET_ACCESS_VPN_PORT_FORWARDING`: defaults to `off` and can be set to `on`to enable port forwarding on the VPN server
- `PRIVATE_INTERNET_ACCESS_VPN_PORT_FORWARDING_STATUS_FILE`: File path to write the forwarded port number to. It defaults to `/tmp/gluetun/forwarded_port`.

## VPN server port forwarding

### Warning

In my experience, port forwarding with PIA is not really working for some reason. It seems to only work for p2p applications, PIA might be doing deep packet inspection on the forwarded port.

From [@ddelange](https://github.com/ddelange) on issue [#464](https://github.com/qdm12/gluetun/issues/464#issuecomment-1091966502), further confirming this:

> PIA replied that their service does not support incoming connections over a forwarded port.
> I also don't understand the answer (I was asking specifically about hosting a webserver on the forwarded port), because incoming connections on the forwarded port seem to work fine e.g. for P2P protocols

### Setup

When `PRIVATE_INTERNET_ACCESS_VPN_PORT_FORWARDING=on`, a port will be forwarded on the VPN server side and written to the file specified by `PRIVATE_INTERNET_ACCESS_VPN_PORT_FORWARDING_STATUS_FILE=/tmp/gluetun/forwarded_port`.

It can be useful to mount this file as a volume to read it from other containers, for example to configure a torrenting client.

You will keep the same forwarded port for 60 days as long as you bind mount the `/gluetun` directory.

You can also use the [HTTP control server](HTTP-Control-server#OpenVPN) to get the port forwarded.

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Region | Hostname | TCP | UDP |
| --- | --- | --- | --- |
| AU Melbourne | `aus-melbourne.privacy.network` | ✅ | ✅ |
| AU Melbourne | `aus-melbourne.privacy.network` | ✅ | ✅ |
| AU Melbourne | `aus-melbourne.privacy.network` | ✅ | ✅ |
| AU Melbourne | `aus-melbourne.privacy.network` | ✅ | ✅ |
| AU Melbourne | `aus-melbourne.privacy.network` | ✅ | ✅ |
| AU Melbourne | `aus-melbourne.privacy.network` | ✅ | ✅ |
| AU Perth | `aus-perth.privacy.network` | ✅ | ✅ |
| AU Perth | `aus-perth.privacy.network` | ✅ | ✅ |
| AU Perth | `aus-perth.privacy.network` | ✅ | ✅ |
| AU Sydney | `au-sydney.privacy.network` | ✅ | ✅ |
| AU Sydney | `au-sydney.privacy.network` | ✅ | ✅ |
| AU Sydney | `au-sydney.privacy.network` | ✅ | ✅ |
| AU Sydney | `au-sydney.privacy.network` | ✅ | ✅ |
| AU Sydney | `au-sydney.privacy.network` | ✅ | ✅ |
| AU Sydney | `au-sydney.privacy.network` | ✅ | ✅ |
| Albania | `al.privacy.network` | ✅ | ✅ |
| Albania | `al.privacy.network` | ✅ | ✅ |
| Albania | `al.privacy.network` | ✅ | ✅ |
| Albania | `al.privacy.network` | ✅ | ✅ |
| Algeria | `dz.privacy.network` | ✅ | ✅ |
| Algeria | `dz.privacy.network` | ✅ | ✅ |
| Andorra | `ad.privacy.network` | ✅ | ✅ |
| Andorra | `ad.privacy.network` | ✅ | ✅ |
| Andorra | `ad.privacy.network` | ✅ | ✅ |
| Argentina | `ar.privacy.network` | ✅ | ✅ |
| Argentina | `ar.privacy.network` | ✅ | ✅ |
| Argentina | `ar.privacy.network` | ✅ | ✅ |
| Argentina | `ar.privacy.network` | ✅ | ✅ |
| Armenia | `yerevan.privacy.network` | ✅ | ✅ |
| Austria | `austria.privacy.network` | ✅ | ✅ |
| Austria | `austria.privacy.network` | ✅ | ✅ |
| Bahamas | `bahamas.privacy.network` | ✅ | ✅ |
| Bahamas | `bahamas.privacy.network` | ✅ | ✅ |
| Bahamas | `bahamas.privacy.network` | ✅ | ✅ |
| Bahamas | `bahamas.privacy.network` | ✅ | ✅ |
| Bangladesh | `bangladesh.privacy.network` | ✅ | ✅ |
| Belgium | `brussels.privacy.network` | ✅ | ✅ |
| Belgium | `brussels.privacy.network` | ✅ | ✅ |
| Belgium | `brussels.privacy.network` | ✅ | ✅ |
| Belgium | `brussels.privacy.network` | ✅ | ✅ |
| Belgium | `brussels.privacy.network` | ✅ | ✅ |
| Bosnia and Herzegovina | `ba.privacy.network` | ✅ | ✅ |
| Bosnia and Herzegovina | `ba.privacy.network` | ✅ | ✅ |
| Brazil | `br.privacy.network` | ✅ | ✅ |
| Brazil | `br.privacy.network` | ✅ | ✅ |
| Brazil | `br.privacy.network` | ✅ | ✅ |
| Brazil | `br.privacy.network` | ✅ | ✅ |
| Bulgaria | `sofia.privacy.network` | ✅ | ✅ |
| Bulgaria | `sofia.privacy.network` | ✅ | ✅ |
| CA Montreal | `ca-montreal.privacy.network` | ✅ | ✅ |
| CA Montreal | `ca-montreal.privacy.network` | ✅ | ✅ |
| CA Montreal | `ca-montreal.privacy.network` | ✅ | ✅ |
| CA Montreal | `ca-montreal.privacy.network` | ✅ | ✅ |
| CA Montreal | `ca-montreal.privacy.network` | ✅ | ✅ |
| CA Ontario | `ca-ontario.privacy.network` | ✅ | ✅ |
| CA Ontario | `ca-ontario.privacy.network` | ✅ | ✅ |
| CA Ontario | `ca-ontario.privacy.network` | ✅ | ✅ |
| CA Ontario | `ca-ontario.privacy.network` | ✅ | ✅ |
| CA Ontario | `ca-ontario.privacy.network` | ✅ | ✅ |
| CA Toronto | `ca-toronto.privacy.network` | ✅ | ✅ |
| CA Toronto | `ca-toronto.privacy.network` | ✅ | ✅ |
| CA Toronto | `ca-toronto.privacy.network` | ✅ | ✅ |
| CA Toronto | `ca-toronto.privacy.network` | ✅ | ✅ |
| CA Toronto | `ca-toronto.privacy.network` | ✅ | ✅ |
| CA Vancouver | `ca-vancouver.privacy.network` | ✅ | ✅ |
| CA Vancouver | `ca-vancouver.privacy.network` | ✅ | ✅ |
| CA Vancouver | `ca-vancouver.privacy.network` | ✅ | ✅ |
| CA Vancouver | `ca-vancouver.privacy.network` | ✅ | ✅ |
| CA Vancouver | `ca-vancouver.privacy.network` | ✅ | ✅ |
| Cambodia | `cambodia.privacy.network` | ✅ | ✅ |
| Cambodia | `cambodia.privacy.network` | ✅ | ✅ |
| China | `china.privacy.network` | ✅ | ✅ |
| China | `china.privacy.network` | ✅ | ✅ |
| Croatia | `zagreb.privacy.network` | ✅ | ✅ |
| Cyprus | `cyprus.privacy.network` | ✅ | ✅ |
| Czech Republic | `czech.privacy.network` | ✅ | ✅ |
| Czech Republic | `czech.privacy.network` | ✅ | ✅ |
| Czech Republic | `czech.privacy.network` | ✅ | ✅ |
| DE Berlin | `de-berlin.privacy.network` | ✅ | ✅ |
| DE Berlin | `de-berlin.privacy.network` | ✅ | ✅ |
| DE Berlin | `de-berlin.privacy.network` | ✅ | ✅ |
| DE Berlin | `de-berlin.privacy.network` | ✅ | ✅ |
| DE Berlin | `de-berlin.privacy.network` | ✅ | ✅ |
| DE Frankfurt | `de-frankfurt.privacy.network` | ✅ | ✅ |
| DE Frankfurt | `de-frankfurt.privacy.network` | ✅ | ✅ |
| DE Frankfurt | `de-frankfurt.privacy.network` | ✅ | ✅ |
| DE Frankfurt | `de-frankfurt.privacy.network` | ✅ | ✅ |
| DE Frankfurt | `de-frankfurt.privacy.network` | ✅ | ✅ |
| Denmark | `denmark.privacy.network` | ✅ | ✅ |
| Denmark | `denmark.privacy.network` | ✅ | ✅ |
| Denmark | `denmark.privacy.network` | ✅ | ✅ |
| Denmark | `denmark.privacy.network` | ✅ | ✅ |
| Egypt | `egypt.privacy.network` | ✅ | ✅ |
| Egypt | `egypt.privacy.network` | ✅ | ✅ |
| Estonia | `ee.privacy.network` | ✅ | ✅ |
| Estonia | `ee.privacy.network` | ✅ | ✅ |
| FI Helsinki | `fi.privacy.network` | ✅ | ✅ |
| FI Helsinki | `fi.privacy.network` | ✅ | ✅ |
| FI Helsinki | `fi.privacy.network` | ✅ | ✅ |
| FI Streaming Optimized | `fi-2.privacy.network` | ✅ | ✅ |
| France | `france.privacy.network` | ✅ | ✅ |
| France | `france.privacy.network` | ✅ | ✅ |
| France | `france.privacy.network` | ✅ | ✅ |
| France | `france.privacy.network` | ✅ | ✅ |
| France | `france.privacy.network` | ✅ | ✅ |
| Georgia | `georgia.privacy.network` | ✅ | ✅ |
| Greece | `gr.privacy.network` | ✅ | ✅ |
| Greece | `gr.privacy.network` | ✅ | ✅ |
| Greenland | `greenland.privacy.network` | ✅ | ✅ |
| Greenland | `greenland.privacy.network` | ✅ | ✅ |
| Greenland | `greenland.privacy.network` | ✅ | ✅ |
| Greenland | `greenland.privacy.network` | ✅ | ✅ |
| Hong Kong | `hk.privacy.network` | ✅ | ✅ |
| Hong Kong | `hk.privacy.network` | ✅ | ✅ |
| Hong Kong | `hk.privacy.network` | ✅ | ✅ |
| Hungary | `hungary.privacy.network` | ✅ | ✅ |
| Hungary | `hungary.privacy.network` | ✅ | ✅ |
| IT Milano | `italy.privacy.network` | ✅ | ✅ |
| IT Milano | `italy.privacy.network` | ✅ | ✅ |
| IT Milano | `italy.privacy.network` | ✅ | ✅ |
| IT Streaming Optimized | `italy-2.privacy.network` | ✅ | ✅ |
| IT Streaming Optimized | `italy-2.privacy.network` | ✅ | ✅ |
| Iceland | `is.privacy.network` | ✅ | ✅ |
| Iceland | `is.privacy.network` | ✅ | ✅ |
| India | `in.privacy.network` | ✅ | ✅ |
| India | `in.privacy.network` | ✅ | ✅ |
| India | `in.privacy.network` | ✅ | ✅ |
| India | `in.privacy.network` | ✅ | ✅ |
| Ireland | `ireland.privacy.network` | ✅ | ✅ |
| Ireland | `ireland.privacy.network` | ✅ | ✅ |
| Ireland | `ireland.privacy.network` | ✅ | ✅ |
| Ireland | `ireland.privacy.network` | ✅ | ✅ |
| Ireland | `ireland.privacy.network` | ✅ | ✅ |
| Isle of Man | `man.privacy.network` | ✅ | ✅ |
| Israel | `israel.privacy.network` | ✅ | ✅ |
| Israel | `israel.privacy.network` | ✅ | ✅ |
| Israel | `israel.privacy.network` | ✅ | ✅ |
| Israel | `israel.privacy.network` | ✅ | ✅ |
| Israel | `israel.privacy.network` | ✅ | ✅ |
| JP Streaming Optimized | `japan-2.privacy.network` | ✅ | ✅ |
| JP Tokyo | `japan.privacy.network` | ✅ | ✅ |
| JP Tokyo | `japan.privacy.network` | ✅ | ✅ |
| JP Tokyo | `japan.privacy.network` | ✅ | ✅ |
| Kazakhstan | `kazakhstan.privacy.network` | ✅ | ✅ |
| Latvia | `lv.privacy.network` | ✅ | ✅ |
| Latvia | `lv.privacy.network` | ✅ | ✅ |
| Latvia | `lv.privacy.network` | ✅ | ✅ |
| Liechtenstein | `liechtenstein.privacy.network` | ✅ | ✅ |
| Lithuania | `lt.privacy.network` | ✅ | ✅ |
| Lithuania | `lt.privacy.network` | ✅ | ✅ |
| Lithuania | `lt.privacy.network` | ✅ | ✅ |
| Luxembourg | `lu.privacy.network` | ✅ | ✅ |
| Luxembourg | `lu.privacy.network` | ✅ | ✅ |
| Luxembourg | `lu.privacy.network` | ✅ | ✅ |
| Luxembourg | `lu.privacy.network` | ✅ | ✅ |
| Macao | `macau.privacy.network` | ✅ | ✅ |
| Macedonia | `mk.privacy.network` | ✅ | ✅ |
| Macedonia | `mk.privacy.network` | ✅ | ✅ |
| Malta | `malta.privacy.network` | ✅ | ✅ |
| Mexico | `mexico.privacy.network` | ✅ | ✅ |
| Mexico | `mexico.privacy.network` | ✅ | ✅ |
| Mexico | `mexico.privacy.network` | ✅ | ✅ |
| Mexico | `mexico.privacy.network` | ✅ | ✅ |
| Mexico | `mexico.privacy.network` | ✅ | ✅ |
| Moldova | `md.privacy.network` | ✅ | ✅ |
| Monaco | `monaco.privacy.network` | ✅ | ✅ |
| Mongolia | `mongolia.privacy.network` | ✅ | ✅ |
| Mongolia | `mongolia.privacy.network` | ✅ | ✅ |
| Montenegro | `montenegro.privacy.network` | ✅ | ✅ |
| Morocco | `morocco.privacy.network` | ✅ | ✅ |
| Netherlands | `nl-amsterdam.privacy.network` | ✅ | ✅ |
| Netherlands | `nl-amsterdam.privacy.network` | ✅ | ✅ |
| Netherlands | `nl-amsterdam.privacy.network` | ✅ | ✅ |
| Netherlands | `nl-amsterdam.privacy.network` | ✅ | ✅ |
| Netherlands | `nl-amsterdam.privacy.network` | ✅ | ✅ |
| New Zealand | `nz.privacy.network` | ✅ | ✅ |
| New Zealand | `nz.privacy.network` | ✅ | ✅ |
| New Zealand | `nz.privacy.network` | ✅ | ✅ |
| Nigeria | `nigeria.privacy.network` | ✅ | ✅ |
| Nigeria | `nigeria.privacy.network` | ✅ | ✅ |
| Norway | `no.privacy.network` | ✅ | ✅ |
| Norway | `no.privacy.network` | ✅ | ✅ |
| Norway | `no.privacy.network` | ✅ | ✅ |
| Norway | `no.privacy.network` | ✅ | ✅ |
| Panama | `panama.privacy.network` | ✅ | ✅ |
| Panama | `panama.privacy.network` | ✅ | ✅ |
| Panama | `panama.privacy.network` | ✅ | ✅ |
| Panama | `panama.privacy.network` | ✅ | ✅ |
| Philippines | `philippines.privacy.network` | ✅ | ✅ |
| Philippines | `philippines.privacy.network` | ✅ | ✅ |
| Poland | `poland.privacy.network` | ✅ | ✅ |
| Poland | `poland.privacy.network` | ✅ | ✅ |
| Portugal | `pt.privacy.network` | ✅ | ✅ |
| Portugal | `pt.privacy.network` | ✅ | ✅ |
| Portugal | `pt.privacy.network` | ✅ | ✅ |
| Portugal | `pt.privacy.network` | ✅ | ✅ |
| Portugal | `pt.privacy.network` | ✅ | ✅ |
| Qatar | `qatar.privacy.network` | ✅ | ✅ |
| Romania | `ro.privacy.network` | ✅ | ✅ |
| Romania | `ro.privacy.network` | ✅ | ✅ |
| Romania | `ro.privacy.network` | ✅ | ✅ |
| Romania | `ro.privacy.network` | ✅ | ✅ |
| SE Stockholm | `sweden.privacy.network` | ✅ | ✅ |
| SE Stockholm | `sweden.privacy.network` | ✅ | ✅ |
| SE Stockholm | `sweden.privacy.network` | ✅ | ✅ |
| SE Stockholm | `sweden.privacy.network` | ✅ | ✅ |
| SE Stockholm | `sweden.privacy.network` | ✅ | ✅ |
| SE Streaming Optimized | `sweden-2.privacy.network` | ✅ | ✅ |
| Saudi Arabia | `saudiarabia.privacy.network` | ✅ | ✅ |
| Serbia | `rs.privacy.network` | ✅ | ✅ |
| Serbia | `rs.privacy.network` | ✅ | ✅ |
| Singapore | `sg.privacy.network` | ✅ | ✅ |
| Singapore | `sg.privacy.network` | ✅ | ✅ |
| Singapore | `sg.privacy.network` | ✅ | ✅ |
| Singapore | `sg.privacy.network` | ✅ | ✅ |
| Slovakia | `sk.privacy.network` | ✅ | ✅ |
| Slovakia | `sk.privacy.network` | ✅ | ✅ |
| South Africa | `za.privacy.network` | ✅ | ✅ |
| South Africa | `za.privacy.network` | ✅ | ✅ |
| South Africa | `za.privacy.network` | ✅ | ✅ |
| Spain | `spain.privacy.network` | ✅ | ✅ |
| Spain | `spain.privacy.network` | ✅ | ✅ |
| Spain | `spain.privacy.network` | ✅ | ✅ |
| Spain | `spain.privacy.network` | ✅ | ✅ |
| Sri Lanka | `srilanka.privacy.network` | ✅ | ✅ |
| Switzerland | `swiss.privacy.network` | ✅ | ✅ |
| Switzerland | `swiss.privacy.network` | ✅ | ✅ |
| Switzerland | `swiss.privacy.network` | ✅ | ✅ |
| Switzerland | `swiss.privacy.network` | ✅ | ✅ |
| Switzerland | `swiss.privacy.network` | ✅ | ✅ |
| Switzerland | `swiss.privacy.network` | ✅ | ✅ |
| Taiwan | `taiwan.privacy.network` | ✅ | ✅ |
| Taiwan | `taiwan.privacy.network` | ✅ | ✅ |
| Taiwan | `taiwan.privacy.network` | ✅ | ✅ |
| Taiwan | `taiwan.privacy.network` | ✅ | ✅ |
| Turkey | `tr.privacy.network` | ✅ | ✅ |
| Turkey | `tr.privacy.network` | ✅ | ✅ |
| UK London | `uk-london.privacy.network` | ✅ | ✅ |
| UK London | `uk-london.privacy.network` | ✅ | ✅ |
| UK London | `uk-london.privacy.network` | ✅ | ✅ |
| UK London | `uk-london.privacy.network` | ✅ | ✅ |
| UK London | `uk-london.privacy.network` | ✅ | ✅ |
| UK London | `uk-london.privacy.network` | ✅ | ✅ |
| UK Manchester | `uk-manchester.privacy.network` | ✅ | ✅ |
| UK Manchester | `uk-manchester.privacy.network` | ✅ | ✅ |
| UK Manchester | `uk-manchester.privacy.network` | ✅ | ✅ |
| UK Manchester | `uk-manchester.privacy.network` | ✅ | ✅ |
| UK Manchester | `uk-manchester.privacy.network` | ✅ | ✅ |
| UK Southampton | `uk-southampton.privacy.network` | ✅ | ✅ |
| UK Southampton | `uk-southampton.privacy.network` | ✅ | ✅ |
| UK Southampton | `uk-southampton.privacy.network` | ✅ | ✅ |
| UK Southampton | `uk-southampton.privacy.network` | ✅ | ✅ |
| UK Southampton | `uk-southampton.privacy.network` | ✅ | ✅ |
| UK Southampton | `uk-southampton.privacy.network` | ✅ | ✅ |
| UK Streaming Optimized | `uk-2.privacy.network` | ✅ | ✅ |
| UK Streaming Optimized | `uk-2.privacy.network` | ✅ | ✅ |
| UK Streaming Optimized | `uk-2.privacy.network` | ✅ | ✅ |
| UK Streaming Optimized | `uk-2.privacy.network` | ✅ | ✅ |
| UK Streaming Optimized | `uk-2.privacy.network` | ✅ | ✅ |
| US Atlanta | `us-atlanta.privacy.network` | ✅ | ✅ |
| US Atlanta | `us-atlanta.privacy.network` | ✅ | ✅ |
| US Atlanta | `us-atlanta.privacy.network` | ✅ | ✅ |
| US Atlanta | `us-atlanta.privacy.network` | ✅ | ✅ |
| US Atlanta | `us-atlanta.privacy.network` | ✅ | ✅ |
| US California | `us-california.privacy.network` | ✅ | ✅ |
| US California | `us-california.privacy.network` | ✅ | ✅ |
| US California | `us-california.privacy.network` | ✅ | ✅ |
| US California | `us-california.privacy.network` | ✅ | ✅ |
| US California | `us-california.privacy.network` | ✅ | ✅ |
| US Chicago | `us-chicago.privacy.network` | ✅ | ✅ |
| US Chicago | `us-chicago.privacy.network` | ✅ | ✅ |
| US Chicago | `us-chicago.privacy.network` | ✅ | ✅ |
| US Chicago | `us-chicago.privacy.network` | ✅ | ✅ |
| US Chicago | `us-chicago.privacy.network` | ✅ | ✅ |
| US Denver | `us-denver.privacy.network` | ✅ | ✅ |
| US Denver | `us-denver.privacy.network` | ✅ | ✅ |
| US Denver | `us-denver.privacy.network` | ✅ | ✅ |
| US Denver | `us-denver.privacy.network` | ✅ | ✅ |
| US Denver | `us-denver.privacy.network` | ✅ | ✅ |
| US East | `us-newjersey.privacy.network` | ✅ | ✅ |
| US East | `us-newjersey.privacy.network` | ✅ | ✅ |
| US East | `us-newjersey.privacy.network` | ✅ | ✅ |
| US East | `us-newjersey.privacy.network` | ✅ | ✅ |
| US East | `us-newjersey.privacy.network` | ✅ | ✅ |
| US Florida | `us-florida.privacy.network` | ✅ | ✅ |
| US Florida | `us-florida.privacy.network` | ✅ | ✅ |
| US Florida | `us-florida.privacy.network` | ✅ | ✅ |
| US Florida | `us-florida.privacy.network` | ✅ | ✅ |
| US Florida | `us-florida.privacy.network` | ✅ | ✅ |
| US Houston | `us-houston.privacy.network` | ✅ | ✅ |
| US Houston | `us-houston.privacy.network` | ✅ | ✅ |
| US Houston | `us-houston.privacy.network` | ✅ | ✅ |
| US Houston | `us-houston.privacy.network` | ✅ | ✅ |
| US Houston | `us-houston.privacy.network` | ✅ | ✅ |
| US Las Vegas | `us-lasvegas.privacy.network` | ✅ | ✅ |
| US Las Vegas | `us-lasvegas.privacy.network` | ✅ | ✅ |
| US Las Vegas | `us-lasvegas.privacy.network` | ✅ | ✅ |
| US Las Vegas | `us-lasvegas.privacy.network` | ✅ | ✅ |
| US Las Vegas | `us-lasvegas.privacy.network` | ✅ | ✅ |
| US New York | `us-newyorkcity.privacy.network` | ✅ | ✅ |
| US New York | `us-newyorkcity.privacy.network` | ✅ | ✅ |
| US New York | `us-newyorkcity.privacy.network` | ✅ | ✅ |
| US New York | `us-newyorkcity.privacy.network` | ✅ | ✅ |
| US New York | `us-newyorkcity.privacy.network` | ✅ | ✅ |
| US New York | `us-newyorkcity.privacy.network` | ✅ | ✅ |
| US Seattle | `us-seattle.privacy.network` | ✅ | ✅ |
| US Seattle | `us-seattle.privacy.network` | ✅ | ✅ |
| US Seattle | `us-seattle.privacy.network` | ✅ | ✅ |
| US Seattle | `us-seattle.privacy.network` | ✅ | ✅ |
| US Seattle | `us-seattle.privacy.network` | ✅ | ✅ |
| US Silicon Valley | `us-siliconvalley.privacy.network` | ✅ | ✅ |
| US Silicon Valley | `us-siliconvalley.privacy.network` | ✅ | ✅ |
| US Silicon Valley | `us-siliconvalley.privacy.network` | ✅ | ✅ |
| US Silicon Valley | `us-siliconvalley.privacy.network` | ✅ | ✅ |
| US Silicon Valley | `us-siliconvalley.privacy.network` | ✅ | ✅ |
| US Streaming Optimized | `us-streaming.privacy.network` | ✅ | ✅ |
| US Streaming Optimized | `us-streaming.privacy.network` | ✅ | ✅ |
| US Texas | `us-texas.privacy.network` | ✅ | ✅ |
| US Texas | `us-texas.privacy.network` | ✅ | ✅ |
| US Texas | `us-texas.privacy.network` | ✅ | ✅ |
| US Texas | `us-texas.privacy.network` | ✅ | ✅ |
| US Texas | `us-texas.privacy.network` | ✅ | ✅ |
| US Washington DC | `us-washingtondc.privacy.network` | ✅ | ✅ |
| US Washington DC | `us-washingtondc.privacy.network` | ✅ | ✅ |
| US Washington DC | `us-washingtondc.privacy.network` | ✅ | ✅ |
| US Washington DC | `us-washingtondc.privacy.network` | ✅ | ✅ |
| US Washington DC | `us-washingtondc.privacy.network` | ✅ | ✅ |
| US West | `us3.privacy.network` | ✅ | ✅ |
| US West | `us3.privacy.network` | ✅ | ✅ |
| US West | `us3.privacy.network` | ✅ | ✅ |
| US West | `us3.privacy.network` | ✅ | ✅ |
| US West | `us3.privacy.network` | ✅ | ✅ |
| Ukraine | `ua.privacy.network` | ✅ | ✅ |
| Ukraine | `ua.privacy.network` | ✅ | ✅ |
| United Arab Emirates | `ae.privacy.network` | ✅ | ✅ |
| United Arab Emirates | `ae.privacy.network` | ✅ | ✅ |
| Venezuela | `venezuela.privacy.network` | ✅ | ✅ |
| Venezuela | `venezuela.privacy.network` | ✅ | ✅ |
| Vietnam | `vietnam.privacy.network` | ✅ | ✅ |
| Vietnam | `vietnam.privacy.network` | ✅ | ✅ |
