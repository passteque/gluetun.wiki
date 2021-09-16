## TLDR

```sh
# OpenVPN
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=windscribe \
-e VPN_TYPE=openvpn \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e REGION=Netherlands qmcgaw/gluetun
```

```sh
# Wireguard
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=windscribe \
-e VPN_TYPE=wireguard \
-e WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU= \
-e WIREGUARD_ADDRESS="10.64.222.21/32" \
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
      - VPNSP=windscribe
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU=
      - WIREGUARD_ADDRESS=10.64.222.21/32
      - REGION=Netherlands
```

## Required environment variables

- `VPNSP=windscribe`

### OpenVPN only

- `OPENVPN_USER`: Your username (get it from a generated config file from [fra.windscribe.com/getconfig/openvpn](https://fra.windscribe.com/getconfig/openvpn))
- `OPENVPN_PASSWORD`: Your password (get it from a generated config file from [fra.windscribe.com/getconfig/openvpn](https://fra.windscribe.com/getconfig/openvpn))

### Wireguard only

- `WIREGUARD_PRIVATE_KEY` is your 32 bytes key in base64 format. Note this is specific by user and the same for all servers.
- `WIREGUARD_ADDRESS` is your IP network interface address in the format `xx.xx.xx.xx/xx`. Note this is specific by user and the same for all servers.

## Optional environment variables

- `REGION`: Comma separated list of [regions](#Servers)
- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)
- `OPENVPN_PORT`: Custom OpenVPN server endpoint port to use, see [this list of ports](https://windscribe.com/getconfig/openvpn)
- `WIREGUARD_ENDPOINT_PORT`: Custom Wireguard server endpoint port to use, which can be one of: `53`, `80`, `123`, `443`, `1194`, `65142`

### VPN server port forwarding

1. Follow the [Windscribe instructions](https://windscribe.com/support/article/37/what-is-ephemeral-port-forwarding-and-how-to-use-it)
1. In your container configuration, set `FIREWALL_VPN_INPUT_PORTS` to the port you have been assigned, for example: `FIREWALL_VPN_INPUT_PORTS=8099`

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Region | City | Hostname |
| --- | --- | --- |
| Albania | Tirana | al-002.whiskergalaxy.com |
| Argentina | Buenos Aires | ar-001.whiskergalaxy.com |
| Argentina | Buenos Aires | ar-003.whiskergalaxy.com |
| Argentina | Buenos Aires | ar-004.whiskergalaxy.com |
| Argentina | Buenos Aires | ar-005.whiskergalaxy.com |
| Argentina | Buenos Aires | ar-006.whiskergalaxy.com |
| Australia | Adelaide  | au-011.whiskergalaxy.com |
| Australia | Adelaide | au-008.whiskergalaxy.com |
| Australia | Brisbane | au-007.whiskergalaxy.com |
| Australia | Brisbane | au-014.whiskergalaxy.com |
| Australia | Canberra | au-010.whiskergalaxy.com |
| Australia | Melbourne  | au-005.whiskergalaxy.com |
| Australia | Melbourne  | au-013.whiskergalaxy.com |
| Australia | Perth | au-004.whiskergalaxy.com |
| Australia | Perth | au-012.whiskergalaxy.com |
| Australia | Sydney | au-009.whiskergalaxy.com |
| Australia | Sydney | au-015.whiskergalaxy.com |
| Austria | Vienna | at-001.whiskergalaxy.com |
| Austria | Vienna | at-002.whiskergalaxy.com |
| Belgium | Brussels | be-001.whiskergalaxy.com |
| Belgium | Brussels | be-002.whiskergalaxy.com |
| Brazil | Sao Paulo | br-004.whiskergalaxy.com |
| Brazil | Sao Paulo | br-005.whiskergalaxy.com |
| Brazil | Sao Paulo | br-006.whiskergalaxy.com |
| Bulgaria | Sofia | bg-001.whiskergalaxy.com |
| Canada East | Halifax | ca-029.whiskergalaxy.com |
| Canada East | Montreal | ca-004.whiskergalaxy.com |
| Canada East | Montreal | ca-027.whiskergalaxy.com |
| Canada East | Montreal | ca-028.whiskergalaxy.com |
| Canada East | Montreal | ca-032.whiskergalaxy.com |
| Canada East | Montreal | ca-033.whiskergalaxy.com |
| Canada East | Montreal | ca-034.whiskergalaxy.com |
| Canada East | Toronto | ca-002.whiskergalaxy.com |
| Canada East | Toronto | ca-009.whiskergalaxy.com |
| Canada East | Toronto | ca-017.whiskergalaxy.com |
| Canada East | Toronto | ca-025.whiskergalaxy.com |
| Canada East | Toronto | ca-026.whiskergalaxy.com |
| Canada East | Toronto | ca-030.whiskergalaxy.com |
| Canada West | Vancouver | ca-west-005.whiskergalaxy.com |
| Canada West | Vancouver | ca-west-011.whiskergalaxy.com |
| Canada West | Vancouver | ca-west-012.whiskergalaxy.com |
| Canada West | Vancouver | ca-west-016.whiskergalaxy.com |
| Canada West | Vancouver | ca-west-017.whiskergalaxy.com |
| Canada West | Vancouver | ca-west-019.whiskergalaxy.com |
| Colombia | Bogota | co-001.whiskergalaxy.com |
| Colombia | Bogota | co-002.whiskergalaxy.com |
| Croatia | Zagreb | hr-002.whiskergalaxy.com |
| Cyprus | Nicosia | cy-001.whiskergalaxy.com |
| Czech Republic | Prague  | cz-002.whiskergalaxy.com |
| Czech Republic | Prague | cz-001.whiskergalaxy.com |
| Denmark | Copenhagen | dk-001.whiskergalaxy.com |
| Denmark | Copenhagen | dk-002.whiskergalaxy.com |
| Estonia | Tallinn | ee-001.whiskergalaxy.com |
| Estonia | Tallinn | ee-002.whiskergalaxy.com |
| Fake Antarctica | Troll | aq-001.whiskergalaxy.com |
| Fake Antarctica | Troll | aq-002.whiskergalaxy.com |
| Finland | Helsinki | fi-002.whiskergalaxy.com |
| Finland | Helsinki | fi-003.whiskergalaxy.com |
| Finland | Helsinki | fi-004.whiskergalaxy.com |
| France | Paris | fr-004.whiskergalaxy.com |
| France | Paris | fr-005.whiskergalaxy.com |
| France | Paris | fr-008.whiskergalaxy.com |
| France | Paris | fr-009.whiskergalaxy.com |
| France | Paris | fr-011.whiskergalaxy.com |
| Germany | Frankfurt | de-003.whiskergalaxy.com |
| Germany | Frankfurt | de-006.whiskergalaxy.com |
| Germany | Frankfurt | de-009.whiskergalaxy.com |
| Germany | Frankfurt | de-010.whiskergalaxy.com |
| Germany | Frankfurt | de-011.whiskergalaxy.com |
| Germany | Frankfurt | de-012.whiskergalaxy.com |
| Greece | Athens | gr-002.whiskergalaxy.com |
| Greece | Athens | gr-004.whiskergalaxy.com |
| Greece | Athens | gr-005.whiskergalaxy.com |
| Hong Kong | Hong Kong | hk-005.whiskergalaxy.com |
| Hong Kong | Hong Kong | hk-006.whiskergalaxy.com |
| Hungary | Budapest | hu-001.whiskergalaxy.com |
| Iceland | Reykjavik | is-001.whiskergalaxy.com |
| Iceland | Reykjavik | is-002.whiskergalaxy.com |
| India | Chennai | in-005.whiskergalaxy.com |
| India | Chennai | in-006.whiskergalaxy.com |
| India | Chennai | in-007.whiskergalaxy.com |
| India | Mumbai | in-009.whiskergalaxy.com |
| India | New Delhi | in-008.whiskergalaxy.com |
| Indonesia | Jakarta | id-002.whiskergalaxy.com |
| Ireland | Dublin | ie-001.whiskergalaxy.com |
| Ireland | Dublin | ie-002.whiskergalaxy.com |
| Ireland | Dublin | ie-003.whiskergalaxy.com |
| Israel | Ashdod | il-002.whiskergalaxy.com |
| Israel | Jerusalem | il-001.whiskergalaxy.com |
| Italy | Milan | it-001.whiskergalaxy.com |
| Italy | Milan | it-004.whiskergalaxy.com |
| Italy | Milan | it-005.whiskergalaxy.com |
| Italy | Rome | it-003.whiskergalaxy.com |
| Italy | Rome | it-006.whiskergalaxy.com |
| Japan | Tokyo | jp-004.whiskergalaxy.com |
| Japan | Tokyo | jp-005.whiskergalaxy.com |
| Latvia | Riga | lv-003.whiskergalaxy.com |
| Latvia | Riga | lv-004.whiskergalaxy.com |
| Lithuania | Siauliai | lt-003.whiskergalaxy.com |
| Malaysia | Kuala Lumpur | my-001.whiskergalaxy.com |
| Malaysia | Kuala Lumpur | my-003.whiskergalaxy.com |
| Mexico | Guadalajara | mx-007.whiskergalaxy.com |
| Mexico | Guadalajara | mx-008.whiskergalaxy.com |
| Mexico | Mexico City | mx-009.whiskergalaxy.com |
| Mexico | Mexico City | mx-010.whiskergalaxy.com |
| Moldova | Chisinau | md-002.whiskergalaxy.com |
| Netherlands | Amsterdam | nl-001.whiskergalaxy.com |
| Netherlands | Amsterdam | nl-005.whiskergalaxy.com |
| Netherlands | Amsterdam | nl-008.whiskergalaxy.com |
| Netherlands | Amsterdam | nl-011.whiskergalaxy.com |
| Netherlands | Amsterdam | nl-012.whiskergalaxy.com |
| Netherlands | Amsterdam | nl-013.whiskergalaxy.com |
| Netherlands | Amsterdam | nl-014.whiskergalaxy.com |
| Netherlands | Amsterdam | nl-015.whiskergalaxy.com |
| New Zealand | Auckland  | nz-003.whiskergalaxy.com |
| New Zealand | Auckland | nz-002.whiskergalaxy.com |
| North Macedonia | Skopje | mk-001.whiskergalaxy.com |
| Norway | Oslo | no-003.whiskergalaxy.com |
| Norway | Oslo | no-006.whiskergalaxy.com |
| Panama | Panama City | pa-001.whiskergalaxy.com |
| Peru | Lima | pe-002.whiskergalaxy.com |
| Philippines | Manila | ph-003.whiskergalaxy.com |
| Philippines | San Antonio | ph-002.whiskergalaxy.com |
| Poland | Warsaw | pl-002.whiskergalaxy.com |
| Poland | Warsaw | pl-004.whiskergalaxy.com |
| Poland | Warsaw | pl-005.whiskergalaxy.com |
| Portugal | Lisbon | pt-002.whiskergalaxy.com |
| Portugal | Lisbon | pt-003.whiskergalaxy.com |
| Romania | Bucharest | ro-006.whiskergalaxy.com |
| Romania | Bucharest | ro-008.whiskergalaxy.com |
| Russia | Moscow | ru-010.whiskergalaxy.com |
| Russia | Moscow | ru-011.whiskergalaxy.com |
| Russia | Saint Petersburg | ru-008.whiskergalaxy.com |
| Russia | Saint Petersburg | ru-009.whiskergalaxy.com |
| Russia | Saint Petersburg | ru-012.whiskergalaxy.com |
| Russia | Saint Petersburg | ru-013.whiskergalaxy.com |
| Serbia | Belgrade | rs-003.whiskergalaxy.com |
| Singapore | Singapore | sg-003.whiskergalaxy.com |
| Singapore | Singapore | sg-004.whiskergalaxy.com |
| Singapore | Singapore | sg-005.whiskergalaxy.com |
| Singapore | Singapore | sg-006.whiskergalaxy.com |
| Singapore | Singapore | sg-007.whiskergalaxy.com |
| Slovakia | Bratislava | sk-001.whiskergalaxy.com |
| South Africa | Johannesburg | za-001.whiskergalaxy.com |
| South Africa | Johannesburg | za-002.whiskergalaxy.com |
| South Africa | Johannesburg | za-003.whiskergalaxy.com |
| South Africa | Johannesburg | za-004.whiskergalaxy.com |
| South Korea | Seoul | kr-001.whiskergalaxy.com |
| South Korea | Seoul | kr-002.whiskergalaxy.com |
| South Korea | Seoul | kr-005.whiskergalaxy.com |
| Spain | Barcelona | es-004.whiskergalaxy.com |
| Spain | Madrid | es-002.whiskergalaxy.com |
| Spain | Madrid | es-003.whiskergalaxy.com |
| Sweden | Stockholm | se-001.whiskergalaxy.com |
| Sweden | Stockholm | se-002.whiskergalaxy.com |
| Sweden | Stockholm | se-003.whiskergalaxy.com |
| Switzerland | Zurich | ch-001.whiskergalaxy.com |
| Switzerland | Zurich | ch-003.whiskergalaxy.com |
| Switzerland | Zurich | ch-005.whiskergalaxy.com |
| Switzerland | Zurich | ch-006.whiskergalaxy.com |
| Switzerland | Zurich | ch-008.whiskergalaxy.com |
| Taiwan | Taipei | tw-008.whiskergalaxy.com |
| Taiwan | Taipei | tw-009.whiskergalaxy.com |
| Taiwan | Taipei | tw-010.whiskergalaxy.com |
| Taiwan | Taipei | tw-011.whiskergalaxy.com |
| Thailand | Bangkok | th-003.whiskergalaxy.com |
| Thailand | Bangkok | th-005.whiskergalaxy.com |
| Thailand | Bangkok | th-006.whiskergalaxy.com |
| Tunisia | Tunis | tn-001.whiskergalaxy.com |
| Turkey | Bursa | tr-001.whiskergalaxy.com |
| Turkey | Istanbul | tr-004.whiskergalaxy.com |
| Turkey | Istanbul | tr-006.whiskergalaxy.com |
| Turkey | Istanbul | tr-009.whiskergalaxy.com |
| Turkey | Istanbul | tr-011.whiskergalaxy.com |
| US Central | Atlanta | us-central-016.whiskergalaxy.com |
| US Central | Atlanta | us-central-020.whiskergalaxy.com |
| US Central | Atlanta | us-central-034.whiskergalaxy.com |
| US Central | Atlanta | us-central-046.whiskergalaxy.com |
| US Central | Atlanta | us-central-049.whiskergalaxy.com |
| US Central | Atlanta | us-central-050.whiskergalaxy.com |
| US Central | Atlanta | us-central-051.whiskergalaxy.com |
| US Central | Atlanta | us-central-054.whiskergalaxy.com |
| US Central | Atlanta | us-central-056.whiskergalaxy.com |
| US Central | Dallas | us-central-014.whiskergalaxy.com |
| US Central | Dallas | us-central-029.whiskergalaxy.com |
| US Central | Dallas | us-central-036.whiskergalaxy.com |
| US Central | Dallas | us-central-037.whiskergalaxy.com |
| US Central | Dallas | us-central-044.whiskergalaxy.com |
| US Central | Dallas | us-central-045.whiskergalaxy.com |
| US Central | Dallas | us-central-055.whiskergalaxy.com |
| US Central | Dallas | us-central-057.whiskergalaxy.com |
| US Central | Dallas | us-central-060.whiskergalaxy.com |
| US Central | Denver | us-central-043.whiskergalaxy.com |
| US Central | Denver | us-central-058.whiskergalaxy.com |
| US Central | Denver | us-central-062.whiskergalaxy.com |
| US Central | Kansas City | us-central-063.whiskergalaxy.com |
| US Central | Salt Lake City | us-central-047.whiskergalaxy.com |
| US Central | Salt Lake City | us-central-052.whiskergalaxy.com |
| US East | Boston | us-east-039.whiskergalaxy.com |
| US East | Boston | us-east-051.whiskergalaxy.com |
| US East | Buffalo | us-east-045.whiskergalaxy.com |
| US East | Buffalo | us-east-065.whiskergalaxy.com |
| US East | Charlotte | us-east-040.whiskergalaxy.com |
| US East | Chicago | us-east-015.whiskergalaxy.com |
| US East | Chicago | us-east-019.whiskergalaxy.com |
| US East | Chicago | us-east-022.whiskergalaxy.com |
| US East | Chicago | us-east-047.whiskergalaxy.com |
| US East | Chicago | us-east-053.whiskergalaxy.com |
| US East | Chicago | us-east-069.whiskergalaxy.com |
| US East | Chicago | us-east-071.whiskergalaxy.com |
| US East | Chicago | us-east-077.whiskergalaxy.com |
| US East | Cleveland | us-east-078.whiskergalaxy.com |
| US East | Columbus | us-east-059.whiskergalaxy.com |
| US East | Detroit | us-east-079.whiskergalaxy.com |
| US East | Miami | us-east-006.whiskergalaxy.com |
| US East | Miami | us-east-012.whiskergalaxy.com |
| US East | Miami | us-east-028.whiskergalaxy.com |
| US East | Miami | us-east-049.whiskergalaxy.com |
| US East | Miami | us-east-067.whiskergalaxy.com |
| US East | New Jersey | us-east-020.whiskergalaxy.com |
| US East | New Jersey | us-east-054.whiskergalaxy.com |
| US East | New York | us-east-013.whiskergalaxy.com |
| US East | New York | us-east-046.whiskergalaxy.com |
| US East | New York | us-east-050.whiskergalaxy.com |
| US East | New York | us-east-064.whiskergalaxy.com |
| US East | New York | us-east-068.whiskergalaxy.com |
| US East | New York | us-east-073.whiskergalaxy.com |
| US East | New York | us-east-074.whiskergalaxy.com |
| US East | Orlando | us-east-052.whiskergalaxy.com |
| US East | Philadelphia | us-east-060.whiskergalaxy.com |
| US East | Philadelphia | us-east-061.whiskergalaxy.com |
| US East | Washington DC | us-east-048.whiskergalaxy.com |
| US East | Washington DC | us-east-055.whiskergalaxy.com |
| US East | Washington DC | us-east-057.whiskergalaxy.com |
| US East | Washington DC | us-east-058.whiskergalaxy.com |
| US West | Bend | us-west-038.whiskergalaxy.com |
| US West | Las Vegas | us-west-018.whiskergalaxy.com |
| US West | Las Vegas | us-west-030.whiskergalaxy.com |
| US West | Los Angeles | us-west-004.whiskergalaxy.com |
| US West | Los Angeles | us-west-015.whiskergalaxy.com |
| US West | Los Angeles | us-west-027.whiskergalaxy.com |
| US West | Los Angeles | us-west-040.whiskergalaxy.com |
| US West | Los Angeles | us-west-044.whiskergalaxy.com |
| US West | Los Angeles | us-west-047.whiskergalaxy.com |
| US West | Los Angeles | us-west-055.whiskergalaxy.com |
| US West | Los Angeles | us-west-059.whiskergalaxy.com |
| US West | Los Angeles | us-west-060.whiskergalaxy.com |
| US West | Los Angeles | us-west-063.whiskergalaxy.com |
| US West | Los Angeles | us-west-065.whiskergalaxy.com |
| US West | Los Angeles | us-west-066.whiskergalaxy.com |
| US West | Phoenix | us-west-046.whiskergalaxy.com |
| US West | Phoenix | us-west-061.whiskergalaxy.com |
| US West | San Francisco | us-west-048.whiskergalaxy.com |
| US West | San Francisco | us-west-053.whiskergalaxy.com |
| US West | San Francisco | us-west-054.whiskergalaxy.com |
| US West | San Jose | us-west-052.whiskergalaxy.com |
| US West | Santa Clara | us-west-050.whiskergalaxy.com |
| US West | Santa Clara | us-west-051.whiskergalaxy.com |
| US West | Seattle | us-west-043.whiskergalaxy.com |
| US West | Seattle | us-west-045.whiskergalaxy.com |
| US West | Seattle | us-west-056.whiskergalaxy.com |
| US West | Seattle | us-west-057.whiskergalaxy.com |
| US West | Seattle | us-west-062.whiskergalaxy.com |
| Ukraine | Kyiv | ua-006.whiskergalaxy.com |
| Ukraine | Kyiv | ua-007.whiskergalaxy.com |
| United Arab Emirates | Dubai | ae-001.whiskergalaxy.com |
| United Kingdom | Edinburgh | uk-026.whiskergalaxy.com |
| United Kingdom | London | uk-007.whiskergalaxy.com |
| United Kingdom | London | uk-013.whiskergalaxy.com |
| United Kingdom | London | uk-014.whiskergalaxy.com |
| United Kingdom | London | uk-015.whiskergalaxy.com |
| United Kingdom | London | uk-017.whiskergalaxy.com |
| United Kingdom | London | uk-021.whiskergalaxy.com |
| United Kingdom | London | uk-022.whiskergalaxy.com |
| United Kingdom | London | uk-024.whiskergalaxy.com |
| United Kingdom | Manchester | uk-008.whiskergalaxy.com |
| United Kingdom | Manchester | uk-010.whiskergalaxy.com |
| United Kingdom | Manchester | uk-025.whiskergalaxy.com |
| Vietnam | Hanoi | vn-001.whiskergalaxy.com |
| Vietnam | Hanoi | vn-002.whiskergalaxy.com |
| Vietnam | Hanoi | vn-003.whiskergalaxy.com |
| WINDFLIX CA | Toronto | wf-ca-003.whiskergalaxy.com |
| WINDFLIX CA | Toronto | wf-ca-004.whiskergalaxy.com |
| WINDFLIX JP | Tokyo | wf-jp-002.whiskergalaxy.com |
| WINDFLIX UK | London | wf-uk-001.whiskergalaxy.com |
| WINDFLIX UK | London | wf-uk-006.whiskergalaxy.com |
| WINDFLIX UK | London | wf-uk-007.whiskergalaxy.com |
| WINDFLIX US | New York | wf-us-010.whiskergalaxy.com |
| WINDFLIX US | New York | wf-us-011.whiskergalaxy.com |
| WINDFLIX US | New York | wf-us-012.whiskergalaxy.com |
| WINDFLIX US | New York | wf-us-013.whiskergalaxy.com |
| WINDFLIX US | New York | wf-us-014.whiskergalaxy.com |
| WINDFLIX US | New York | wf-us-015.whiskergalaxy.com |
