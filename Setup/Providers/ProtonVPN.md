## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=protonvpn \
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
      - VPNSP=protonvpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - COUNTRY=Netherlands
```

## Required environment variables

- `VPNSP=protonvpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `COUNTRY`: Comma separated list of [countries](#Servers)
- `REGION`: Comma separated list of [regions](#Servers)
- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_NAME`: Comma separated list of [server names](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)
- `FREE_ONLY`: Filter only free tier servers by setting it to `on`. It defaults to `off`.
- `OPENVPN_PORT`: Custom OpenVPN server endpoint port to use
  - For TCP: `443`, `5995` or `8443`
  - For UDP: `80`, `443`, `1194`, `4569`, `5060`
  - Defaults are `1194` for UDP and `443` for TCP

## Multi hop regions

Simply set the `SERVER_NAME` or `SERVER_HOSTNAME` environment variable to a hostname corresponding to a multi hop region (see [Servers](#Servers)).

For example setting `SERVER_NAME=CH-US#1` or setting `SERVER_HOSTNAME=ch-us-01a.protonvpn.com` would set a multi hop with entry in Switzerland and exit in the US.

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Region | City | Server name | Server hostname |
| --- | --- | --- | --- | --- |
| Argentina | | | CH-AR#1 | ch-ar-01a.protonvpn.com |
| Argentina | | | SE-AR#1 | se-ar-01a.protonvpn.com |
| Argentina | | Buenos Aires | AR#1 | ar-01.protonvpn.com |
| Argentina | | Buenos Aires | AR#2 | ar-02.protonvpn.com |
| Argentina | | Buenos Aires | AR#3 | ar-03.protonvpn.com |
| Argentina | | Buenos Aires | AR#4 | ar-04.protonvpn.com |
| Argentina | | Buenos Aires | AR#5 | ar-05.protonvpn.com |
| Argentina | | Buenos Aires | AR#6 | ar-06.protonvpn.com |
| Argentina | | Buenos Aires | AR#7 | ar-07.protonvpn.com |
| Argentina | | Buenos Aires | AR#8 | ar-08.protonvpn.com |
| Australia | | | CH-AU#1 | ch-au-01a.protonvpn.com |
| Australia | | | CH-AU#1 | ch-au-01b.protonvpn.com |
| Australia | | | CH-AU#1 | ch-au-01c.protonvpn.com |
| Australia | | | SE-AU#1 | se-au-01a.protonvpn.com |
| Australia | | | SE-AU#1 | se-au-01b.protonvpn.com |
| Australia | | | SE-AU#1 | se-au-01c.protonvpn.com |
| Australia | | Adelaide | AU#37 | au-37.protonvpn.com |
| Australia | | Adelaide | AU#38 | au-38.protonvpn.com |
| Australia | | Adelaide | AU#39 | au-39.protonvpn.com |
| Australia | | Adelaide | AU#40 | au-40.protonvpn.com |
| Australia | | Brisbane | AU#41 | au-41.protonvpn.com |
| Australia | | Brisbane | AU#42 | au-42.protonvpn.com |
| Australia | | Brisbane | AU#43 | au-43.protonvpn.com |
| Australia | | Brisbane | AU#44 | au-44.protonvpn.com |
| Australia | | Perth | AU#17 | au-17.protonvpn.com |
| Australia | | Perth | AU#18 | au-18.protonvpn.com |
| Australia | | Perth | AU#19 | au-19.protonvpn.com |
| Australia | | Perth | AU#20 | au-20.protonvpn.com |
| Australia | | Perth | AU#29 | au-29.protonvpn.com |
| Australia | | Perth | AU#30 | au-30.protonvpn.com |
| Australia | | Perth | AU#31 | au-31.protonvpn.com |
| Australia | | Perth | AU#32 | au-32.protonvpn.com |
| Australia | | Perth | AU#33 | au-33.protonvpn.com |
| Australia | | Perth | AU#34 | au-34.protonvpn.com |
| Australia | | Perth | AU#35 | au-35.protonvpn.com |
| Australia | | Perth | AU#36 | au-36.protonvpn.com |
| Australia | | Sydney | AU#13 | au-13.protonvpn.com |
| Australia | | Sydney | AU#14 | au-14.protonvpn.com |
| Australia | | Sydney | AU#15 | au-15.protonvpn.com |
| Australia | | Sydney | AU#16 | au-16.protonvpn.com |
| Australia | | Sydney | AU#21 | au-21.protonvpn.com |
| Australia | | Sydney | AU#22 | au-22.protonvpn.com |
| Australia | | Sydney | AU#23 | au-23.protonvpn.com |
| Australia | | Sydney | AU#24 | au-24.protonvpn.com |
| Australia | | Sydney | AU#25 | au-25.protonvpn.com |
| Australia | | Sydney | AU#26 | au-26.protonvpn.com |
| Australia | | Sydney | AU#27 | au-27.protonvpn.com |
| Australia | | Sydney | AU#28 | au-28.protonvpn.com |
| Austria | | | CH-AT#1 | ch-at-01a.protonvpn.com |
| Austria | | | CH-AT#1 | ch-at-01b.protonvpn.com |
| Austria | | | CH-AT#1 | ch-at-01c.protonvpn.com |
| Austria | | | CH-AT#1 | ch-at-01d.protonvpn.com |
| Austria | | | IS-AT#1 | is-at-01a.protonvpn.com |
| Austria | | | IS-AT#1 | is-at-01b.protonvpn.com |
| Austria | | Vienna | AT#1 | at-01.protonvpn.com |
| Austria | | Vienna | AT#10 | at-10.protonvpn.com |
| Austria | | Vienna | AT#11 | at-11.protonvpn.com |
| Austria | | Vienna | AT#12 | at-12.protonvpn.com |
| Austria | | Vienna | AT#13 | at-13.protonvpn.com |
| Austria | | Vienna | AT#14 | at-14.protonvpn.com |
| Austria | | Vienna | AT#15 | at-15.protonvpn.com |
| Austria | | Vienna | AT#16 | at-16.protonvpn.com |
| Austria | | Vienna | AT#2 | at-02.protonvpn.com |
| Austria | | Vienna | AT#3 | at-03.protonvpn.com |
| Austria | | Vienna | AT#4 | at-04.protonvpn.com |
| Austria | | Vienna | AT#5 | at-05.protonvpn.com |
| Austria | | Vienna | AT#6 | at-06.protonvpn.com |
| Austria | | Vienna | AT#7 | at-07.protonvpn.com |
| Austria | | Vienna | AT#8 | at-08.protonvpn.com |
| Austria | | Vienna | AT#9 | at-09.protonvpn.com |
| Belgium | | | CH-BE#1 | ch-be-01a.protonvpn.com |
| Belgium | | | IS-BE#1 | is-be-01a.protonvpn.com |
| Belgium | | | IS-BE#1 | is-be-01b.protonvpn.com |
| Belgium | | | IS-BE#1 | is-be-01c.protonvpn.com |
| Belgium | | | IS-BE#1 | is-be-01d.protonvpn.com |
| Belgium | | Brussels | BE#1 | be-01.protonvpn.com |
| Belgium | | Brussels | BE#10 | be-10.protonvpn.com |
| Belgium | | Brussels | BE#11 | be-11.protonvpn.com |
| Belgium | | Brussels | BE#12 | be-12.protonvpn.com |
| Belgium | | Brussels | BE#13 | be-13.protonvpn.com |
| Belgium | | Brussels | BE#14 | be-14.protonvpn.com |
| Belgium | | Brussels | BE#15 | be-15.protonvpn.com |
| Belgium | | Brussels | BE#16 | be-16.protonvpn.com |
| Belgium | | Brussels | BE#2 | be-02.protonvpn.com |
| Belgium | | Brussels | BE#3 | be-03.protonvpn.com |
| Belgium | | Brussels | BE#4 | be-04.protonvpn.com |
| Belgium | | Brussels | BE#5 | be-05.protonvpn.com |
| Belgium | | Brussels | BE#6 | be-06.protonvpn.com |
| Belgium | | Brussels | BE#7 | be-07.protonvpn.com |
| Belgium | | Brussels | BE#8 | be-08.protonvpn.com |
| Belgium | | Brussels | BE#9 | be-09.protonvpn.com |
| Brazil | | | IS-BR#1 | is-br-01a.protonvpn.com |
| Brazil | | São Paulo | BR#5 | br-05.protonvpn.com |
| Brazil | | São Paulo | BR#6 | br-06.protonvpn.com |
| Brazil | | São Paulo | BR#7 | br-07.protonvpn.com |
| Brazil | | São Paulo | BR#8 | br-08.protonvpn.com |
| Bulgaria | | | CH-BG#1 | ch-bg-01a.protonvpn.com |
| Bulgaria | | | CH-BG#1 | ch-bg-01b.protonvpn.com |
| Bulgaria | | Sofia | BG#1 | bg-01.protonvpn.com |
| Bulgaria | | Sofia | BG#2 | bg-02.protonvpn.com |
| Bulgaria | | Sofia | BG#3 | bg-03.protonvpn.com |
| Bulgaria | | Sofia | BG#4 | bg-04.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01a.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01b.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01c.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01d.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01e.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01f.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01g.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01h.protonvpn.com |
| Canada | | | CH-CA#1 | ch-ca-01i.protonvpn.com |
| Canada | | | IS-CA#1 | is-ca-01a.protonvpn.com |
| Canada | | | IS-CA#1 | is-ca-01b.protonvpn.com |
| Canada | | | IS-CA#1 | is-ca-01e.protonvpn.com |
| Canada | | | SE-CA#1 | se-ca-01a.protonvpn.com |
| Canada | | Montreal | CA#17 | ca-17.protonvpn.com |
| Canada | | Montreal | CA#18 | ca-18.protonvpn.com |
| Canada | | Montreal | CA#19 | ca-19.protonvpn.com |
| Canada | | Montreal | CA#20 | ca-20.protonvpn.com |
| Canada | | Montreal | CA#21 | ca-21.protonvpn.com |
| Canada | | Montreal | CA#22 | ca-22.protonvpn.com |
| Canada | | Montreal | CA#23 | ca-23.protonvpn.com |
| Canada | | Montreal | CA#24 | ca-24.protonvpn.com |
| Canada | | Montreal | CA#25 | ca-25.protonvpn.com |
| Canada | | Montreal | CA#26 | ca-26.protonvpn.com |
| Canada | | Montreal | CA#27 | ca-27.protonvpn.com |
| Canada | | Montreal | CA#28 | ca-28.protonvpn.com |
| Canada | | Montreal | CA#29 | ca-29.protonvpn.com |
| Canada | | Montreal | CA#30 | ca-30.protonvpn.com |
| Canada | | Montreal | CA#31 | ca-31.protonvpn.com |
| Canada | | Montreal | CA#32 | ca-32.protonvpn.com |
| Canada | | Montreal | CA#41 | ca-41.protonvpn.com |
| Canada | | Montreal | CA#42 | ca-42.protonvpn.com |
| Canada | | Montreal | CA#43 | ca-43.protonvpn.com |
| Canada | | Montreal | CA#44 | ca-44.protonvpn.com |
| Canada | | Montreal | CA#45 | ca-45.protonvpn.com |
| Canada | | Montreal | CA#46 | ca-46.protonvpn.com |
| Canada | | Montreal | CA#47 | ca-47.protonvpn.com |
| Canada | | Montreal | CA#48 | ca-48.protonvpn.com |
| Canada | | Toronto | CA#1 | ca-01.protonvpn.com |
| Canada | | Toronto | CA#13 | ca-13.protonvpn.com |
| Canada | | Toronto | CA#14 | ca-14.protonvpn.com |
| Canada | | Toronto | CA#15 | ca-15.protonvpn.com |
| Canada | | Toronto | CA#16 | ca-16.protonvpn.com |
| Canada | | Toronto | CA#2 | ca-02.protonvpn.com |
| Canada | | Toronto | CA#3 | ca-03.protonvpn.com |
| Canada | | Toronto | CA#37 | ca-37.protonvpn.com |
| Canada | | Toronto | CA#38 | ca-38.protonvpn.com |
| Canada | | Toronto | CA#39 | ca-39.protonvpn.com |
| Canada | | Toronto | CA#4 | ca-04.protonvpn.com |
| Canada | | Toronto | CA#40 | ca-40.protonvpn.com |
| Canada | | Vancouver | CA#33 | ca-33.protonvpn.com |
| Canada | | Vancouver | CA#34 | ca-34.protonvpn.com |
| Canada | | Vancouver | CA#35 | ca-35.protonvpn.com |
| Canada | | Vancouver | CA#36 | ca-36.protonvpn.com |
| Canada | | Vancouver | CA#5 | ca-05.protonvpn.com |
| Canada | | Vancouver | CA#6 | ca-06.protonvpn.com |
| Canada | | Vancouver | CA#7 | ca-07.protonvpn.com |
| Canada | | Vancouver | CA#8 | ca-08.protonvpn.com |
| Chile | | | CH-CL#1 | ch-cl-01b.protonvpn.com |
| Chile | | Santiago | CL#1 | cl-01b.protonvpn.com |
| Chile | | Santiago | CL#2 | cl-02b.protonvpn.com |
| Chile | | Santiago | CL#3 | cl-03b.protonvpn.com |
| Chile | | Santiago | CL#4 | cl-04b.protonvpn.com |
| Chile | | Santiago | CL#5 | cl-05b.protonvpn.com |
| Chile | | Santiago | CL#6 | cl-06b.protonvpn.com |
| Chile | | Santiago | CL#7 | cl-07b.protonvpn.com |
| Chile | | Santiago | CL#8 | cl-08b.protonvpn.com |
| Colombia | | | CH-CO#1 | ch-co-01a.protonvpn.com |
| Colombia | | Bogota | CO#1 | co-01.protonvpn.com |
| Colombia | | Bogota | CO#2 | co-02.protonvpn.com |
| Colombia | | Bogota | CO#3 | co-03.protonvpn.com |
| Colombia | | Bogota | CO#4 | co-04.protonvpn.com |
| Colombia | | Bogota | CO#5 | co-05.protonvpn.com |
| Colombia | | Bogota | CO#6 | co-06.protonvpn.com |
| Colombia | | Bogota | CO#7 | co-07.protonvpn.com |
| Colombia | | Bogota | CO#8 | co-08.protonvpn.com |
| Costa Rica | | | IS-CR#1 | is-cr-01a.protonvpn.com |
| Costa Rica | | San José | CR#1 | cr-01.protonvpn.com |
| Costa Rica | | San José | CR#2 | cr-02.protonvpn.com |
| Costa Rica | | San José | CR#3 | cr-03.protonvpn.com |
| Costa Rica | | San José | CR#4 | cr-04.protonvpn.com |
| Cyprus | | | CH-CY#1 | ch-cy-01a.protonvpn.com |
| Cyprus | | Limassol | CY#1 | cy-01.protonvpn.com |
| Cyprus | | Limassol | CY#2 | cy-02.protonvpn.com |
| Cyprus | | Limassol | CY#3 | cy-03.protonvpn.com |
| Cyprus | | Limassol | CY#4 | cy-04.protonvpn.com |
| Czech Republic | | | CH-CZ#1 | ch-cz-01a.protonvpn.com |
| Czech Republic | | | CH-CZ#1 | ch-cz-01b.protonvpn.com |
| Czech Republic | | | CH-CZ#1 | ch-cz-01c.protonvpn.com |
| Czech Republic | | Prague | CZ#1 | cz-01.protonvpn.com |
| Czech Republic | | Prague | CZ#13 | cz-13.protonvpn.com |
| Czech Republic | | Prague | CZ#14 | cz-14.protonvpn.com |
| Czech Republic | | Prague | CZ#15 | cz-15.protonvpn.com |
| Czech Republic | | Prague | CZ#16 | cz-16.protonvpn.com |
| Czech Republic | | Prague | CZ#17 | cz-17.protonvpn.com |
| Czech Republic | | Prague | CZ#18 | cz-18.protonvpn.com |
| Czech Republic | | Prague | CZ#19 | cz-19.protonvpn.com |
| Czech Republic | | Prague | CZ#2 | cz-02.protonvpn.com |
| Czech Republic | | Prague | CZ#20 | cz-20.protonvpn.com |
| Czech Republic | | Prague | CZ#3 | cz-03.protonvpn.com |
| Czech Republic | | Prague | CZ#4 | cz-04.protonvpn.com |
| Denmark | | | CH-DK#1 | ch-dk-01a.protonvpn.com |
| Denmark | | | CH-DK#1 | ch-dk-01b.protonvpn.com |
| Denmark | | | IS-DK#1 | is-dk-01a.protonvpn.com |
| Denmark | | Copenhagen | DK#1 | dk-01.protonvpn.com |
| Denmark | | Copenhagen | DK#13 | dk-13.protonvpn.com |
| Denmark | | Copenhagen | DK#14 | dk-14.protonvpn.com |
| Denmark | | Copenhagen | DK#15 | dk-15.protonvpn.com |
| Denmark | | Copenhagen | DK#16 | dk-16.protonvpn.com |
| Denmark | | Copenhagen | DK#17 | dk-17.protonvpn.com |
| Denmark | | Copenhagen | DK#18 | dk-18.protonvpn.com |
| Denmark | | Copenhagen | DK#19 | dk-19.protonvpn.com |
| Denmark | | Copenhagen | DK#2 | dk-02.protonvpn.com |
| Denmark | | Copenhagen | DK#20 | dk-20.protonvpn.com |
| Denmark | | Copenhagen | DK#21 | dk-21.protonvpn.com |
| Denmark | | Copenhagen | DK#22 | dk-22.protonvpn.com |
| Denmark | | Copenhagen | DK#23 | dk-23.protonvpn.com |
| Denmark | | Copenhagen | DK#24 | dk-24.protonvpn.com |
| Denmark | | Copenhagen | DK#3 | dk-03.protonvpn.com |
| Denmark | | Copenhagen | DK#4 | dk-04.protonvpn.com |
| Estonia | | | CH-EE#1 | ch-ee-01a.protonvpn.com |
| Estonia | | | SE-EE#1 | se-ee-01a.protonvpn.com |
| Estonia | | | SE-EE#1 | se-ee-01b.protonvpn.com |
| Estonia | | Tallinn | EE#1 | ee-01.protonvpn.com |
| Estonia | | Tallinn | EE#2 | ee-02.protonvpn.com |
| Estonia | | Tallinn | EE#3 | ee-03.protonvpn.com |
| Estonia | | Tallinn | EE#4 | ee-04.protonvpn.com |
| Estonia | | Tallinn | EE#5 | ee-05.protonvpn.com |
| Estonia | | Tallinn | EE#6 | ee-06.protonvpn.com |
| Estonia | | Tallinn | EE#7 | ee-07.protonvpn.com |
| Estonia | | Tallinn | EE#8 | ee-08.protonvpn.com |
| Finland | | | CH-FI#1 | ch-fi-01a.protonvpn.com |
| Finland | | | SE-FI#1 | se-fi-01a.protonvpn.com |
| Finland | | | SE-FI#1 | se-fi-01b.protonvpn.com |
| Finland | | | SE-FI#1 | se-fi-01c.protonvpn.com |
| Finland | | Helsinki | FI#1 | fi-01.protonvpn.com |
| Finland | | Helsinki | FI#2 | fi-02.protonvpn.com |
| Finland | | Helsinki | FI#3 | fi-03.protonvpn.com |
| Finland | | Helsinki | FI#4 | fi-04.protonvpn.com |
| France | | | CH-FR#1 | ch-fr-01a.protonvpn.com |
| France | | | CH-FR#1 | ch-fr-01b.protonvpn.com |
| France | | | CH-FR#1 | ch-fr-01c.protonvpn.com |
| France | | | CH-FR#1 | ch-fr-01d.protonvpn.com |
| France | | | CH-FR#1 | ch-fr-01e.protonvpn.com |
| France | | | CH-FR#1 | ch-fr-01f.protonvpn.com |
| France | | | FR#13-TOR | fr-13-tor.protonvpn.com |
| France | | | IS-FR#1 | is-fr-01a.protonvpn.com |
| France | | | SE-FR#1 | se-fr-01c.protonvpn.com |
| France | | | SE-FR#1 | se-fr-01d.protonvpn.com |
| France | | | SE-FR#1 | se-fr-01e.protonvpn.com |
| France | | Paris | FR#10 | fr-10.protonvpn.com |
| France | | Paris | FR#11 | fr-11.protonvpn.com |
| France | | Paris | FR#12 | fr-12.protonvpn.com |
| France | | Paris | FR#21 | fr-21.protonvpn.com |
| France | | Paris | FR#22 | fr-22.protonvpn.com |
| France | | Paris | FR#23 | fr-23.protonvpn.com |
| France | | Paris | FR#24 | fr-24.protonvpn.com |
| France | | Paris | FR#25 | fr-25.protonvpn.com |
| France | | Paris | FR#26 | fr-26.protonvpn.com |
| France | | Paris | FR#27 | fr-27.protonvpn.com |
| France | | Paris | FR#28 | fr-28.protonvpn.com |
| France | | Paris | FR#29 | fr-29.protonvpn.com |
| France | | Paris | FR#30 | fr-30.protonvpn.com |
| France | | Paris | FR#31 | fr-31.protonvpn.com |
| France | | Paris | FR#32 | fr-32.protonvpn.com |
| France | | Paris | FR#33 | fr-33.protonvpn.com |
| France | | Paris | FR#34 | fr-34.protonvpn.com |
| France | | Paris | FR#35 | fr-35.protonvpn.com |
| France | | Paris | FR#36 | fr-36.protonvpn.com |
| France | | Paris | FR#37 | fr-37.protonvpn.com |
| France | | Paris | FR#38 | fr-38.protonvpn.com |
| France | | Paris | FR#39 | fr-39.protonvpn.com |
| France | | Paris | FR#40 | fr-40.protonvpn.com |
| France | | Paris | FR#41 | fr-41.protonvpn.com |
| France | | Paris | FR#42 | fr-42.protonvpn.com |
| France | | Paris | FR#43 | fr-43.protonvpn.com |
| France | | Paris | FR#44 | fr-44.protonvpn.com |
| France | | Paris | FR#45 | fr-45.protonvpn.com |
| France | | Paris | FR#46 | fr-46.protonvpn.com |
| France | | Paris | FR#47 | fr-47.protonvpn.com |
| France | | Paris | FR#48 | fr-48.protonvpn.com |
| France | | Paris | FR#49 | fr-49.protonvpn.com |
| France | | Paris | FR#50 | fr-50.protonvpn.com |
| France | | Paris | FR#51 | fr-51.protonvpn.com |
| France | | Paris | FR#52 | fr-52.protonvpn.com |
| France | | Paris | FR#53 | fr-53.protonvpn.com |
| France | | Paris | FR#54 | fr-54.protonvpn.com |
| France | | Paris | FR#55 | fr-55.protonvpn.com |
| France | | Paris | FR#56 | fr-56.protonvpn.com |
| France | | Paris | FR#57 | fr-57.protonvpn.com |
| France | | Paris | FR#58 | fr-58.protonvpn.com |
| France | | Paris | FR#59 | fr-59.protonvpn.com |
| France | | Paris | FR#60 | fr-60.protonvpn.com |
| France | | Paris | FR#9 | fr-09.protonvpn.com |
| Germany | | | CH-DE#1 | ch-de-01a.protonvpn.com |
| Germany | | | CH-DE#1 | ch-de-01b.protonvpn.com |
| Germany | | | CH-DE#1 | ch-de-01c.protonvpn.com |
| Germany | | | CH-DE#1 | ch-de-01d.protonvpn.com |
| Germany | | | CH-DE#1 | ch-de-01e.protonvpn.com |
| Germany | | | DE#7-TOR | de-07-tor.protonvpn.com |
| Germany | | | IS-DE#1 | is-de-01a.protonvpn.com |
| Germany | | | IS-DE#1 | is-de-01b.protonvpn.com |
| Germany | | | IS-DE#1 | is-de-01c.protonvpn.com |
| Germany | | | IS-DE#1 | is-de-01d.protonvpn.com |
| Germany | | | IS-DE#1 | is-de-01e.protonvpn.com |
| Germany | | | IS-DE#1 | is-de-01f.protonvpn.com |
| Germany | | Berlin | DE#13 | de-13.protonvpn.com |
| Germany | | Berlin | DE#14 | de-14.protonvpn.com |
| Germany | | Berlin | DE#15 | de-15.protonvpn.com |
| Germany | | Berlin | DE#16 | de-16.protonvpn.com |
| Germany | | Berlin | DE#17 | de-17.protonvpn.com |
| Germany | | Berlin | DE#18 | de-18.protonvpn.com |
| Germany | | Berlin | DE#19 | de-19.protonvpn.com |
| Germany | | Berlin | DE#20 | de-20.protonvpn.com |
| Germany | | Berlin | DE#33 | de-33.protonvpn.com |
| Germany | | Berlin | DE#34 | de-34.protonvpn.com |
| Germany | | Berlin | DE#35 | de-35.protonvpn.com |
| Germany | | Frankfurt | DE#1 | de-01.protonvpn.com |
| Germany | | Frankfurt | DE#10 | de-10.protonvpn.com |
| Germany | | Frankfurt | DE#11 | de-11.protonvpn.com |
| Germany | | Frankfurt | DE#2 | de-02.protonvpn.com |
| Germany | | Frankfurt | DE#21 | de-21.protonvpn.com |
| Germany | | Frankfurt | DE#22 | de-22.protonvpn.com |
| Germany | | Frankfurt | DE#23 | de-23.protonvpn.com |
| Germany | | Frankfurt | DE#24 | de-24.protonvpn.com |
| Germany | | Frankfurt | DE#25 | de-25.protonvpn.com |
| Germany | | Frankfurt | DE#26 | de-26.protonvpn.com |
| Germany | | Frankfurt | DE#27 | de-27.protonvpn.com |
| Germany | | Frankfurt | DE#28 | de-28.protonvpn.com |
| Germany | | Frankfurt | DE#29 | de-29.protonvpn.com |
| Germany | | Frankfurt | DE#3 | de-03.protonvpn.com |
| Germany | | Frankfurt | DE#30 | de-30.protonvpn.com |
| Germany | | Frankfurt | DE#31 | de-31.protonvpn.com |
| Germany | | Frankfurt | DE#32 | de-32.protonvpn.com |
| Germany | | Frankfurt | DE#37 | de-37.protonvpn.com |
| Germany | | Frankfurt | DE#38 | de-38.protonvpn.com |
| Germany | | Frankfurt | DE#39 | de-39.protonvpn.com |
| Germany | | Frankfurt | DE#4 | de-04.protonvpn.com |
| Germany | | Frankfurt | DE#40 | de-40.protonvpn.com |
| Germany | | Frankfurt | DE#41 | de-41.protonvpn.com |
| Germany | | Frankfurt | DE#42 | de-42.protonvpn.com |
| Germany | | Frankfurt | DE#43 | de-43.protonvpn.com |
| Germany | | Frankfurt | DE#44 | de-44.protonvpn.com |
| Germany | | Frankfurt | DE#45 | de-45.protonvpn.com |
| Germany | | Frankfurt | DE#46 | de-46.protonvpn.com |
| Germany | | Frankfurt | DE#47 | de-47.protonvpn.com |
| Germany | | Frankfurt | DE#48 | de-48.protonvpn.com |
| Germany | | Frankfurt | DE#49 | de-49.protonvpn.com |
| Germany | | Frankfurt | DE#50 | de-50.protonvpn.com |
| Germany | | Frankfurt | DE#51 | de-51.protonvpn.com |
| Germany | | Frankfurt | DE#52 | de-52.protonvpn.com |
| Germany | | Frankfurt | DE#9 | de-09.protonvpn.com |
| Greece | | | CH-GR#1 | ch-gr-01a.protonvpn.com |
| Greece | | Athens | GR#1 | gr-01.protonvpn.com |
| Greece | | Athens | GR#2 | gr-02.protonvpn.com |
| Greece | | Athens | GR#3 | gr-03.protonvpn.com |
| Greece | | Athens | GR#4 | gr-04.protonvpn.com |
| Greece | | Athens | GR#5 | gr-05.protonvpn.com |
| Greece | | Athens | GR#6 | gr-06.protonvpn.com |
| Greece | | Athens | GR#7 | gr-07.protonvpn.com |
| Greece | | Athens | GR#8 | gr-08.protonvpn.com |
| Hong Kong | | | CH-HK#1 | ch-hk-01a.protonvpn.com |
| Hong Kong | | | HK#5-TOR | hk-05-tor.protonvpn.com |
| Hong Kong | | | IS-HK#1 | is-hk-01a.protonvpn.com |
| Hong Kong | | | SE-HK#1 | se-hk-01a.protonvpn.com |
| Hong Kong | | | SE-HK#1 | se-hk-01b.protonvpn.com |
| Hong Kong | | | SE-HK#1 | se-hk-01c.protonvpn.com |
| Hong Kong | | Hong Kong | HK#1 | hk-01.protonvpn.com |
| Hong Kong | | Hong Kong | HK#10 | hk-10.protonvpn.com |
| Hong Kong | | Hong Kong | HK#11 | hk-11.protonvpn.com |
| Hong Kong | | Hong Kong | HK#12 | hk-12.protonvpn.com |
| Hong Kong | | Hong Kong | HK#13 | hk-13.protonvpn.com |
| Hong Kong | | Hong Kong | HK#14 | hk-14.protonvpn.com |
| Hong Kong | | Hong Kong | HK#15 | hk-15.protonvpn.com |
| Hong Kong | | Hong Kong | HK#16 | hk-16.protonvpn.com |
| Hong Kong | | Hong Kong | HK#17 | hk-17.protonvpn.com |
| Hong Kong | | Hong Kong | HK#2 | hk-02.protonvpn.com |
| Hong Kong | | Hong Kong | HK#3 | hk-03.protonvpn.com |
| Hong Kong | | Hong Kong | HK#4 | hk-04.protonvpn.com |
| Hong Kong | | Hong Kong | HK#6 | hk-06.protonvpn.com |
| Hong Kong | | Hong Kong | HK#7 | hk-07.protonvpn.com |
| Hong Kong | | Hong Kong | HK#8 | hk-08.protonvpn.com |
| Hong Kong | | Hong Kong | HK#9 | hk-09.protonvpn.com |
| Hungary | | | CH-HU#1 | ch-hu-01a.protonvpn.com |
| Hungary | | | IS-HU#1 | is-hu-01a.protonvpn.com |
| Hungary | | Budapest | HU#1 | hu-01.protonvpn.com |
| Hungary | | Budapest | HU#10 | hu-10.protonvpn.com |
| Hungary | | Budapest | HU#11 | hu-11.protonvpn.com |
| Hungary | | Budapest | HU#12 | hu-12.protonvpn.com |
| Hungary | | Budapest | HU#2 | hu-02.protonvpn.com |
| Hungary | | Budapest | HU#3 | hu-03.protonvpn.com |
| Hungary | | Budapest | HU#4 | hu-04.protonvpn.com |
| Hungary | | Budapest | HU#5 | hu-05.protonvpn.com |
| Hungary | | Budapest | HU#6 | hu-06.protonvpn.com |
| Hungary | | Budapest | HU#7 | hu-07.protonvpn.com |
| Hungary | | Budapest | HU#8 | hu-08.protonvpn.com |
| Hungary | | Budapest | HU#9 | hu-09.protonvpn.com |
| Iceland | | Reykjavik | IS#1 | is-01.protonvpn.com |
| Iceland | | Reykjavik | IS#2 | is-02.protonvpn.com |
| Iceland | | Reykjavik | IS#3 | is-03.protonvpn.com |
| Iceland | | Reykjavik | IS#4 | is-04.protonvpn.com |
| Iceland | | Reykjavik | IS#5 | is-05.protonvpn.com |
| Iceland | | Reykjavik | IS#6 | is-06.protonvpn.com |
| Iceland | | Reykjavik | IS#7 | is-07.protonvpn.com |
| Iceland | | Reykjavik | IS#8 | is-08.protonvpn.com |
| India | | | CH-IN#1 | ch-in-01b.protonvpn.com |
| India | | | CH-IN#1 | ch-in-01c.protonvpn.com |
| India | | Mumbai | IN#10 | in-10.protonvpn.com |
| India | | Mumbai | IN#3 | in-03.protonvpn.com |
| India | | Mumbai | IN#4 | in-04.protonvpn.com |
| India | | Mumbai | IN#5 | in-05.protonvpn.com |
| India | | Mumbai | IN#6 | in-06.protonvpn.com |
| India | | Mumbai | IN#7 | in-07.protonvpn.com |
| India | | Mumbai | IN#8 | in-08.protonvpn.com |
| India | | Mumbai | IN#9 | in-09.protonvpn.com |
| India | | Pune | IN#1 | in-01b.protonvpn.com |
| India | | Pune | IN#2 | in-02b.protonvpn.com |
| Ireland | | | CH-IE#1 | ch-ie-01a.protonvpn.com |
| Ireland | | | IS-IE#1 | is-ie-01a.protonvpn.com |
| Ireland | | | IS-IE#1 | is-ie-01b.protonvpn.com |
| Ireland | | | IS-IE#1 | is-ie-01c.protonvpn.com |
| Ireland | | Dublin | IE#1 | ie-01.protonvpn.com |
| Ireland | | Dublin | IE#10 | ie-10.protonvpn.com |
| Ireland | | Dublin | IE#11 | ie-11.protonvpn.com |
| Ireland | | Dublin | IE#12 | ie-12.protonvpn.com |
| Ireland | | Dublin | IE#2 | ie-02.protonvpn.com |
| Ireland | | Dublin | IE#3 | ie-03.protonvpn.com |
| Ireland | | Dublin | IE#4 | ie-04.protonvpn.com |
| Ireland | | Dublin | IE#5 | ie-05.protonvpn.com |
| Ireland | | Dublin | IE#6 | ie-06.protonvpn.com |
| Ireland | | Dublin | IE#7 | ie-07.protonvpn.com |
| Ireland | | Dublin | IE#8 | ie-08.protonvpn.com |
| Ireland | | Dublin | IE#9 | ie-09.protonvpn.com |
| Israel | | Tel Aviv | IL#1 | il-01b.protonvpn.com |
| Israel | | Tel Aviv | IL#2 | il-02b.protonvpn.com |
| Israel | | Tel Aviv | IL#3 | il-03b.protonvpn.com |
| Israel | | Tel Aviv | IL#4 | il-04b.protonvpn.com |
| Israel | | Tel Aviv | IS-IL#1 | is-il-01c.protonvpn.com |
| Israel | | Tel Aviv | IS-IL#1 | is-il-01d.protonvpn.com |
| Italy | | | CH-IT#1 | ch-it-01a.protonvpn.com |
| Italy | | | CH-IT#1 | ch-it-01b.protonvpn.com |
| Italy | | | IS-IT#1 | is-it-01a.protonvpn.com |
| Italy | | Milan | IT#1 | it-01.protonvpn.com |
| Italy | | Milan | IT#10 | it-10.protonvpn.com |
| Italy | | Milan | IT#11 | it-11.protonvpn.com |
| Italy | | Milan | IT#12 | it-12.protonvpn.com |
| Italy | | Milan | IT#13 | it-13.protonvpn.com |
| Italy | | Milan | IT#14 | it-14.protonvpn.com |
| Italy | | Milan | IT#15 | it-15.protonvpn.com |
| Italy | | Milan | IT#16 | it-16.protonvpn.com |
| Italy | | Milan | IT#2 | it-02.protonvpn.com |
| Italy | | Milan | IT#3 | it-03.protonvpn.com |
| Italy | | Milan | IT#4 | it-04.protonvpn.com |
| Italy | | Milan | IT#5 | it-05.protonvpn.com |
| Italy | | Milan | IT#6 | it-06.protonvpn.com |
| Italy | | Milan | IT#7 | it-07.protonvpn.com |
| Italy | | Milan | IT#8 | it-08.protonvpn.com |
| Italy | | Milan | IT#9 | it-09.protonvpn.com |
| Japan | | | CH-JP#1 | ch-jp-01a.protonvpn.com |
| Japan | | | JP-FREE#1 | lxc-jp-11.protonvpn.com |
| Japan | | | JP-FREE#1 | lxc-jp-11.protonvpn.com |
| Japan | | | JP-FREE#1 | lxc-jp-11.protonvpn.com |
| Japan | | | JP-FREE#1 | lxc-jp-11.protonvpn.com |
| Japan | | | JP-FREE#2 | lxc-jp-10.protonvpn.com |
| Japan | | | JP-FREE#2 | lxc-jp-10.protonvpn.com |
| Japan | | | JP-FREE#2 | lxc-jp-10.protonvpn.com |
| Japan | | | JP-FREE#2 | lxc-jp-10.protonvpn.com |
| Japan | | | JP-FREE#3 | lxc-jp-13.protonvpn.com |
| Japan | | | JP-FREE#3 | lxc-jp-13.protonvpn.com |
| Japan | | | JP-FREE#3 | lxc-jp-13.protonvpn.com |
| Japan | | | JP-FREE#3 | lxc-jp-13.protonvpn.com |
| Japan | | | JP-FREE#3 | lxc-jp-15.protonvpn.com |
| Japan | | | JP-FREE#3 | lxc-jp-15.protonvpn.com |
| Japan | | | JP-FREE#3 | lxc-jp-15.protonvpn.com |
| Japan | | | JP-FREE#3 | lxc-jp-15.protonvpn.com |
| Japan | | | SE-JP#1 | se-jp-01a.protonvpn.com |
| Japan | | | SE-JP#1 | se-jp-01d.protonvpn.com |
| Japan | | Osaka | JP#51 | jp-51.protonvpn.com |
| Japan | | Osaka | JP#52 | jp-52.protonvpn.com |
| Japan | | Osaka | JP#53 | jp-53.protonvpn.com |
| Japan | | Osaka | JP#54 | jp-54.protonvpn.com |
| Japan | | Osaka | JP#55 | jp-55.protonvpn.com |
| Japan | | Osaka | JP#56 | jp-56.protonvpn.com |
| Japan | | Osaka | JP#57 | jp-57.protonvpn.com |
| Japan | | Osaka | JP#58 | jp-58.protonvpn.com |
| Japan | | Tokyo | JP#10 | jp-10.protonvpn.com |
| Japan | | Tokyo | JP#11 | jp-11.protonvpn.com |
| Japan | | Tokyo | JP#12 | jp-12.protonvpn.com |
| Japan | | Tokyo | JP#43 | jp-43.protonvpn.com |
| Japan | | Tokyo | JP#44 | jp-44.protonvpn.com |
| Japan | | Tokyo | JP#45 | jp-45.protonvpn.com |
| Japan | | Tokyo | JP#46 | jp-46.protonvpn.com |
| Japan | | Tokyo | JP#47 | jp-47.protonvpn.com |
| Japan | | Tokyo | JP#48 | jp-48.protonvpn.com |
| Japan | | Tokyo | JP#49 | jp-49.protonvpn.com |
| Japan | | Tokyo | JP#50 | jp-50.protonvpn.com |
| Japan | | Tokyo | JP#9 | jp-09.protonvpn.com |
| Korea | | | CH-KR#1 | ch-kr-01d.protonvpn.com |
| Korea | | | SE-KR#1 | se-kr-01d.protonvpn.com |
| Korea | | Seoul | KR#10 | kr-10.protonvpn.com |
| Korea | | Seoul | KR#11 | kr-11.protonvpn.com |
| Korea | | Seoul | KR#12 | kr-12.protonvpn.com |
| Korea | | Seoul | KR#5 | kr-05.protonvpn.com |
| Korea | | Seoul | KR#6 | kr-06.protonvpn.com |
| Korea | | Seoul | KR#7 | kr-07.protonvpn.com |
| Korea | | Seoul | KR#8 | kr-08.protonvpn.com |
| Korea | | Seoul | KR#9 | kr-09.protonvpn.com |
| Latvia | | | CH-LV#1 | ch-lv-01a.protonvpn.com |
| Latvia | | | CH-LV#1 | ch-lv-01b.protonvpn.com |
| Latvia | | Riga | LV#1 | lv-01.protonvpn.com |
| Latvia | | Riga | LV#2 | lv-02.protonvpn.com |
| Latvia | | Riga | LV#3 | lv-03.protonvpn.com |
| Latvia | | Riga | LV#4 | lv-04.protonvpn.com |
| Latvia | | Riga | LV#5 | lv-05.protonvpn.com |
| Latvia | | Riga | LV#6 | lv-06.protonvpn.com |
| Latvia | | Riga | LV#7 | lv-07.protonvpn.com |
| Latvia | | Riga | LV#8 | lv-08.protonvpn.com |
| Lithuania | | | CH-LT#1 | ch-lt-01a.protonvpn.com |
| Lithuania | | | SE-LT#1 | se-lt-01a.protonvpn.com |
| Lithuania | | Siauliai | LT#1 | lt-01.protonvpn.com |
| Lithuania | | Siauliai | LT#2 | lt-02.protonvpn.com |
| Lithuania | | Siauliai | LT#3 | lt-03.protonvpn.com |
| Lithuania | | Siauliai | LT#4 | lt-04.protonvpn.com |
| Lithuania | | Siauliai | LT#5 | lt-05.protonvpn.com |
| Lithuania | | Siauliai | LT#6 | lt-06.protonvpn.com |
| Lithuania | | Siauliai | LT#7 | lt-07.protonvpn.com |
| Lithuania | | Siauliai | LT#8 | lt-08.protonvpn.com |
| Luxembourg | | | CH-LU#1 | ch-lu-01d.protonvpn.com |
| Luxembourg | | | CH-LU#1 | ch-lu-01e.protonvpn.com |
| Luxembourg | | | IS-LU#1 | is-lu-01a.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#10 | lu-10.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#11 | lu-11.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#12 | lu-12.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#13 | lu-13.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#14 | lu-14.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#15 | lu-15.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#16 | lu-16.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#5 | lu-05.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#6 | lu-06.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#7 | lu-07.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#8 | lu-08.protonvpn.com |
| Luxembourg | | Luxembourg City | LU#9 | lu-09.protonvpn.com |
| Malaysia | | | CH-MY#1 | ch-my-01a.protonvpn.com |
| Malaysia | | Johor Bahru | MY#1 | my-01.protonvpn.com |
| Malaysia | | Johor Bahru | MY#2 | my-02.protonvpn.com |
| Malaysia | | Johor Bahru | MY#3 | my-03.protonvpn.com |
| Malaysia | | Johor Bahru | MY#4 | my-04.protonvpn.com |
| Malaysia | | Johor Bahru | MY#5 | my-05.protonvpn.com |
| Malaysia | | Johor Bahru | MY#6 | my-06.protonvpn.com |
| Malaysia | | Johor Bahru | MY#7 | my-07.protonvpn.com |
| Malaysia | | Johor Bahru | MY#8 | my-08.protonvpn.com |
| Moldova | | | CH-MD#1 | ch-md-01a.protonvpn.com |
| Moldova | | | SE-MD#1 | se-md-01a.protonvpn.com |
| Moldova | | | SE-MD#1 | se-md-01b.protonvpn.com |
| Moldova | | Chisinau | MD#1 | md-01.protonvpn.com |
| Moldova | | Chisinau | MD#2 | md-02.protonvpn.com |
| Moldova | | Chisinau | MD#3 | md-03.protonvpn.com |
| Moldova | | Chisinau | MD#4 | md-04.protonvpn.com |
| Moldova | | Chisinau | MD#5 | md-05.protonvpn.com |
| Moldova | | Chisinau | MD#6 | md-06.protonvpn.com |
| Moldova | | Chisinau | MD#7 | md-07.protonvpn.com |
| Moldova | | Chisinau | MD#8 | md-08.protonvpn.com |
| Netherlands | | | CH-NL#1 | ch-nl-01a.protonvpn.com |
| Netherlands | | | CH-NL#1 | ch-nl-01b.protonvpn.com |
| Netherlands | | | IS-NL#1 | is-nl-01a.protonvpn.com |
| Netherlands | | | IS-NL#1 | is-nl-01b.protonvpn.com |
| Netherlands | | | IS-NL#1 | is-nl-01c.protonvpn.com |
| Netherlands | | | IS-NL#1 | is-nl-01d.protonvpn.com |
| Netherlands | | | IS-NL#1 | is-nl-01e.protonvpn.com |
| Netherlands | | | IS-NL#1 | is-nl-01f.protonvpn.com |
| Netherlands | | | IS-NL#1 | is-nl-01h.protonvpn.com |
| Netherlands | | | IS-NL#1 | is-nl-01i.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-02.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-02.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-02.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-03.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-03.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-03.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-04.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-04.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-04.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-05.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-05.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-05.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-06.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-06.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-06.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-09.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-09.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-09.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-09.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-10.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-10.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-11.protonvpn.com |
| Netherlands | | | NL-FREE#1 | lxc-nl-11.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-02.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-03.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-04.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-05.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-06.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-10.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-10.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-11.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-11.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-21.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-21.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-21.protonvpn.com |
| Netherlands | | | NL-FREE#2 | lxc-nl-21.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-12.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-12.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-12.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-12.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-16.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-16.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-16.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-16.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-17.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-17.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-17.protonvpn.com |
| Netherlands | | | NL-FREE#3 | lxc-nl-17.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-22.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-22.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-22.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-22.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-23.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-23.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-23.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-23.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-24.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-24.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-24.protonvpn.com |
| Netherlands | | | NL-FREE#4 | lxc-nl-24.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-25.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-25.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-25.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-25.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-26.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-26.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-26.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-26.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-27.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-27.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-27.protonvpn.com |
| Netherlands | | | NL-FREE#5 | lxc-nl-27.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-33.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-33.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-33.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-33.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-34.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-34.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-34.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-34.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-35.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-35.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-35.protonvpn.com |
| Netherlands | | | NL-FREE#6 | lxc-nl-35.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-36.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-36.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-36.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-36.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-37.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-37.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-37.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-37.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-38.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-38.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-38.protonvpn.com |
| Netherlands | | | NL-FREE#7 | lxc-nl-38.protonvpn.com |
| Netherlands | | | NL-FREE#8 | nl-208.protonvpn.com |
| Netherlands | | | NL-FREE#9 | nl-218.protonvpn.com |
| Netherlands | | | SE-NL#1 | se-nl-01a.protonvpn.com |
| Netherlands | | | SE-NL#1 | se-nl-01b.protonvpn.com |
| Netherlands | | | SE-NL#1 | se-nl-01c.protonvpn.com |
| Netherlands | | | SE-NL#1 | se-nl-01d.protonvpn.com |
| Netherlands | | | SE-NL#1 | se-nl-01e.protonvpn.com |
| Netherlands | | Amsterdam | NL#1 | nl-01.protonvpn.com |
| Netherlands | | Amsterdam | NL#10 | nl-10.protonvpn.com |
| Netherlands | | Amsterdam | NL#11 | nl-11.protonvpn.com |
| Netherlands | | Amsterdam | NL#12 | nl-12.protonvpn.com |
| Netherlands | | Amsterdam | NL#13 | nl-13.protonvpn.com |
| Netherlands | | Amsterdam | NL#14 | nl-14.protonvpn.com |
| Netherlands | | Amsterdam | NL#15 | nl-15.protonvpn.com |
| Netherlands | | Amsterdam | NL#16 | nl-16.protonvpn.com |
| Netherlands | | Amsterdam | NL#17 | nl-17.protonvpn.com |
| Netherlands | | Amsterdam | NL#18 | nl-18.protonvpn.com |
| Netherlands | | Amsterdam | NL#19 | nl-19.protonvpn.com |
| Netherlands | | Amsterdam | NL#2 | nl-02.protonvpn.com |
| Netherlands | | Amsterdam | NL#20 | nl-20.protonvpn.com |
| Netherlands | | Amsterdam | NL#21 | nl-21.protonvpn.com |
| Netherlands | | Amsterdam | NL#22 | nl-22.protonvpn.com |
| Netherlands | | Amsterdam | NL#23 | nl-23.protonvpn.com |
| Netherlands | | Amsterdam | NL#24 | nl-24.protonvpn.com |
| Netherlands | | Amsterdam | NL#25 | nl-25.protonvpn.com |
| Netherlands | | Amsterdam | NL#26 | nl-26.protonvpn.com |
| Netherlands | | Amsterdam | NL#27 | nl-27.protonvpn.com |
| Netherlands | | Amsterdam | NL#28 | nl-28.protonvpn.com |
| Netherlands | | Amsterdam | NL#3 | nl-03.protonvpn.com |
| Netherlands | | Amsterdam | NL#37 | nl-37.protonvpn.com |
| Netherlands | | Amsterdam | NL#38 | nl-38.protonvpn.com |
| Netherlands | | Amsterdam | NL#39 | nl-39.protonvpn.com |
| Netherlands | | Amsterdam | NL#4 | nl-04.protonvpn.com |
| Netherlands | | Amsterdam | NL#40 | nl-40.protonvpn.com |
| Netherlands | | Amsterdam | NL#41 | nl-41.protonvpn.com |
| Netherlands | | Amsterdam | NL#42 | nl-42.protonvpn.com |
| Netherlands | | Amsterdam | NL#43 | nl-43.protonvpn.com |
| Netherlands | | Amsterdam | NL#44 | nl-44.protonvpn.com |
| Netherlands | | Amsterdam | NL#45 | nl-45.protonvpn.com |
| Netherlands | | Amsterdam | NL#46 | nl-46.protonvpn.com |
| Netherlands | | Amsterdam | NL#47 | nl-47.protonvpn.com |
| Netherlands | | Amsterdam | NL#48 | nl-48.protonvpn.com |
| Netherlands | | Amsterdam | NL#49 | nl-49.protonvpn.com |
| Netherlands | | Amsterdam | NL#5 | nl-05.protonvpn.com |
| Netherlands | | Amsterdam | NL#50 | nl-50.protonvpn.com |
| Netherlands | | Amsterdam | NL#51 | nl-51.protonvpn.com |
| Netherlands | | Amsterdam | NL#52 | nl-52.protonvpn.com |
| Netherlands | | Amsterdam | NL#57 | nl-57.protonvpn.com |
| Netherlands | | Amsterdam | NL#58 | nl-58.protonvpn.com |
| Netherlands | | Amsterdam | NL#59 | nl-59.protonvpn.com |
| Netherlands | | Amsterdam | NL#6 | nl-06.protonvpn.com |
| Netherlands | | Amsterdam | NL#60 | nl-60.protonvpn.com |
| Netherlands | | Amsterdam | NL#69 | nl-69.protonvpn.com |
| Netherlands | | Amsterdam | NL#7 | nl-07.protonvpn.com |
| Netherlands | | Amsterdam | NL#70 | nl-70.protonvpn.com |
| Netherlands | | Amsterdam | NL#71 | nl-71.protonvpn.com |
| Netherlands | | Amsterdam | NL#72 | nl-72.protonvpn.com |
| Netherlands | | Amsterdam | NL#8 | nl-08.protonvpn.com |
| Netherlands | | Amsterdam | NL#9 | nl-09.protonvpn.com |
| Netherlands | | Rotterdam | NL#73 | nl-73.protonvpn.com |
| Netherlands | | Rotterdam | NL#74 | nl-74.protonvpn.com |
| Netherlands | | Rotterdam | NL#75 | nl-75.protonvpn.com |
| Netherlands | | Rotterdam | NL#76 | nl-76.protonvpn.com |
| Netherlands | | Rotterdam | NL#77 | nl-77.protonvpn.com |
| Netherlands | | Rotterdam | NL#78 | nl-78.protonvpn.com |
| Netherlands | | Rotterdam | NL#79 | nl-79.protonvpn.com |
| Netherlands | | Rotterdam | NL#80 | nl-80.protonvpn.com |
| Netherlands | | Steenbergen | NL#29 | nl-29.protonvpn.com |
| Netherlands | | Steenbergen | NL#30 | nl-30.protonvpn.com |
| Netherlands | | Steenbergen | NL#31 | nl-31.protonvpn.com |
| Netherlands | | Steenbergen | NL#32 | nl-32.protonvpn.com |
| Netherlands | | Steenbergen | NL#33 | nl-33.protonvpn.com |
| Netherlands | | Steenbergen | NL#34 | nl-34.protonvpn.com |
| Netherlands | | Steenbergen | NL#35 | nl-35.protonvpn.com |
| Netherlands | | Steenbergen | NL#36 | nl-36.protonvpn.com |
| Netherlands | | Steenbergen | NL#53 | nl-53.protonvpn.com |
| Netherlands | | Steenbergen | NL#54 | nl-54.protonvpn.com |
| Netherlands | | Steenbergen | NL#55 | nl-55.protonvpn.com |
| Netherlands | | Steenbergen | NL#56 | nl-56.protonvpn.com |
| Netherlands | | Steenbergen | NL#81 | nl-81.protonvpn.com |
| Netherlands | | Steenbergen | NL#82 | nl-82.protonvpn.com |
| Netherlands | | Steenbergen | NL#83 | nl-83.protonvpn.com |
| Netherlands | | Steenbergen | NL#84 | nl-84.protonvpn.com |
| New Zealand | | | CH-NZ#1 | ch-nz-01a.protonvpn.com |
| New Zealand | | | SE-NZ#1 | se-nz-01b.protonvpn.com |
| New Zealand | | Auckland | NZ#10 | nz-10.protonvpn.com |
| New Zealand | | Auckland | NZ#11 | nz-11.protonvpn.com |
| New Zealand | | Auckland | NZ#12 | nz-12.protonvpn.com |
| New Zealand | | Auckland | NZ#13 | nz-13.protonvpn.com |
| New Zealand | | Auckland | NZ#14 | nz-14.protonvpn.com |
| New Zealand | | Auckland | NZ#15 | nz-15.protonvpn.com |
| New Zealand | | Auckland | NZ#16 | nz-16.protonvpn.com |
| New Zealand | | Auckland | NZ#17 | nz-17.protonvpn.com |
| New Zealand | | Auckland | NZ#18 | nz-18.protonvpn.com |
| New Zealand | | Auckland | NZ#19 | nz-19.protonvpn.com |
| New Zealand | | Auckland | NZ#20 | nz-20.protonvpn.com |
| New Zealand | | Auckland | NZ#5 | nz-05.protonvpn.com |
| New Zealand | | Auckland | NZ#6 | nz-06.protonvpn.com |
| New Zealand | | Auckland | NZ#7 | nz-07.protonvpn.com |
| New Zealand | | Auckland | NZ#8 | nz-08.protonvpn.com |
| New Zealand | | Auckland | NZ#9 | nz-09.protonvpn.com |
| Norway | | | CH-NO#1 | ch-no-01a.protonvpn.com |
| Norway | | | IS-NO#1 | is-no-01a.protonvpn.com |
| Norway | | | IS-NO#1 | is-no-01b.protonvpn.com |
| Norway | | | IS-NO#1 | is-no-01c.protonvpn.com |
| Norway | | | IS-NO#1 | is-no-01d.protonvpn.com |
| Norway | | | SE-NO#1 | se-no-01a.protonvpn.com |
| Norway | | Oslo | NO#1 | no-01.protonvpn.com |
| Norway | | Oslo | NO#10 | no-10.protonvpn.com |
| Norway | | Oslo | NO#11 | no-11.protonvpn.com |
| Norway | | Oslo | NO#12 | no-12.protonvpn.com |
| Norway | | Oslo | NO#13 | no-13.protonvpn.com |
| Norway | | Oslo | NO#14 | no-14.protonvpn.com |
| Norway | | Oslo | NO#15 | no-15.protonvpn.com |
| Norway | | Oslo | NO#16 | no-16.protonvpn.com |
| Norway | | Oslo | NO#17 | no-17.protonvpn.com |
| Norway | | Oslo | NO#18 | no-18.protonvpn.com |
| Norway | | Oslo | NO#19 | no-19.protonvpn.com |
| Norway | | Oslo | NO#2 | no-02.protonvpn.com |
| Norway | | Oslo | NO#20 | no-20.protonvpn.com |
| Norway | | Oslo | NO#3 | no-03.protonvpn.com |
| Norway | | Oslo | NO#4 | no-04.protonvpn.com |
| Norway | | Oslo | NO#5 | no-05.protonvpn.com |
| Norway | | Oslo | NO#6 | no-06.protonvpn.com |
| Norway | | Oslo | NO#7 | no-07.protonvpn.com |
| Norway | | Oslo | NO#8 | no-08.protonvpn.com |
| Norway | | Oslo | NO#9 | no-09.protonvpn.com |
| Peru | | | CH-PE#1 | ch-pe-01a.protonvpn.com |
| Peru | | Lima | PE#1 | pe-01.protonvpn.com |
| Peru | | Lima | PE#2 | pe-02.protonvpn.com |
| Peru | | Lima | PE#3 | pe-03.protonvpn.com |
| Peru | | Lima | PE#4 | pe-04.protonvpn.com |
| Peru | | Lima | PE#5 | pe-05.protonvpn.com |
| Peru | | Lima | PE#6 | pe-06.protonvpn.com |
| Peru | | Lima | PE#7 | pe-07.protonvpn.com |
| Peru | | Lima | PE#8 | pe-08.protonvpn.com |
| Poland | | | CH-PL#1 | ch-pl-01a.protonvpn.com |
| Poland | | | CH-PL#1 | ch-pl-01b.protonvpn.com |
| Poland | | | CH-PL#1 | ch-pl-01c.protonvpn.com |
| Poland | | | CH-PL#1 | ch-pl-01d.protonvpn.com |
| Poland | | Warsaw | PL#1 | pl-01.protonvpn.com |
| Poland | | Warsaw | PL#13 | pl-13.protonvpn.com |
| Poland | | Warsaw | PL#14 | pl-14.protonvpn.com |
| Poland | | Warsaw | PL#15 | pl-15.protonvpn.com |
| Poland | | Warsaw | PL#16 | pl-16.protonvpn.com |
| Poland | | Warsaw | PL#17 | pl-17.protonvpn.com |
| Poland | | Warsaw | PL#18 | pl-18.protonvpn.com |
| Poland | | Warsaw | PL#19 | pl-19.protonvpn.com |
| Poland | | Warsaw | PL#2 | pl-02.protonvpn.com |
| Poland | | Warsaw | PL#20 | pl-20.protonvpn.com |
| Poland | | Warsaw | PL#21 | pl-21.protonvpn.com |
| Poland | | Warsaw | PL#22 | lxc-pl-04.protonvpn.com |
| Poland | | Warsaw | PL#23 | lxc-pl-04.protonvpn.com |
| Poland | | Warsaw | PL#24 | lxc-pl-04.protonvpn.com |
| Poland | | Warsaw | PL#3 | pl-03.protonvpn.com |
| Poland | | Warsaw | PL#4 | pl-04.protonvpn.com |
| Portugal | | | CH-PT#1 | ch-pt-01d.protonvpn.com |
| Portugal | | | SE-PT#1 | se-pt-01d.protonvpn.com |
| Portugal | | Lisbon | PT#10 | pt-10b.protonvpn.com |
| Portugal | | Lisbon | PT#11 | pt-11b.protonvpn.com |
| Portugal | | Lisbon | PT#12 | pt-12b.protonvpn.com |
| Portugal | | Lisbon | PT#5 | pt-05b.protonvpn.com |
| Portugal | | Lisbon | PT#6 | pt-06b.protonvpn.com |
| Portugal | | Lisbon | PT#7 | pt-07b.protonvpn.com |
| Portugal | | Lisbon | PT#8 | pt-08b.protonvpn.com |
| Portugal | | Lisbon | PT#9 | pt-09b.protonvpn.com |
| Romania | | | CH-RO#1 | ch-ro-01a.protonvpn.com |
| Romania | | | CH-RO#1 | ch-ro-01b.protonvpn.com |
| Romania | | Bucharest | RO#1 | ro-01.protonvpn.com |
| Romania | | Bucharest | RO#2 | ro-02.protonvpn.com |
| Romania | | Bucharest | RO#3 | ro-03.protonvpn.com |
| Romania | | Bucharest | RO#4 | ro-04.protonvpn.com |
| Romania | | Bucharest | RO#5 | ro-05.protonvpn.com |
| Romania | | Bucharest | RO#6 | ro-06.protonvpn.com |
| Romania | | Bucharest | RO#7 | ro-07.protonvpn.com |
| Romania | | Bucharest | RO#8 | ro-08.protonvpn.com |
| Russian Federation | | | IS-RU#1 | is-ru-01a.protonvpn.com |
| Russian Federation | | | IS-RU#1 | is-ru-01b.protonvpn.com |
| Russian Federation | | | IS-RU#1 | is-ru-01c.protonvpn.com |
| Russian Federation | | | SE-RU#1 | se-ru-01a.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#1 | ru-01.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#10 | ru-10.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#11 | ru-11.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#12 | ru-12.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#13 | ru-13.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#14 | ru-14.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#15 | ru-15.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#16 | ru-16.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#2 | ru-02.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#3 | ru-03.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#4 | ru-04.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#5 | ru-05.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#6 | ru-06.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#7 | ru-07.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#8 | ru-08.protonvpn.com |
| Russian Federation | | Saint Petersburg | RU#9 | ru-09.protonvpn.com |
| Serbia | | | CH-RS#1 | ch-rs-01a.protonvpn.com |
| Serbia | | Belgrade | RS#1 | rs-01.protonvpn.com |
| Serbia | | Belgrade | RS#2 | rs-02.protonvpn.com |
| Serbia | | Belgrade | RS#3 | rs-03.protonvpn.com |
| Serbia | | Belgrade | RS#4 | rs-04.protonvpn.com |
| Serbia | | Belgrade | RS#5 | rs-05.protonvpn.com |
| Serbia | | Belgrade | RS#6 | rs-06.protonvpn.com |
| Serbia | | Belgrade | RS#7 | rs-07.protonvpn.com |
| Serbia | | Belgrade | RS#8 | rs-08.protonvpn.com |
| Singapore | | | CH-SG#1 | ch-sg-01b.protonvpn.com |
| Singapore | | | CH-SG#1 | ch-sg-01c.protonvpn.com |
| Singapore | | | CH-SG#1 | ch-sg-01d.protonvpn.com |
| Singapore | | | CH-SG#1 | ch-sg-01e.protonvpn.com |
| Singapore | | | CH-SG#1 | ch-sg-01f.protonvpn.com |
| Singapore | | | CH-SG#1 | ch-sg-01g.protonvpn.com |
| Singapore | | | SE-SG#1 | se-sg-01a.protonvpn.com |
| Singapore | | Singapore | SG#21 | sg-21.protonvpn.com |
| Singapore | | Singapore | SG#22 | sg-22.protonvpn.com |
| Singapore | | Singapore | SG#23 | sg-23.protonvpn.com |
| Singapore | | Singapore | SG#24 | sg-24.protonvpn.com |
| Singapore | | Singapore | SG#25 | sg-25.protonvpn.com |
| Singapore | | Singapore | SG#26 | sg-26.protonvpn.com |
| Singapore | | Singapore | SG#27 | sg-27.protonvpn.com |
| Singapore | | Singapore | SG#28 | sg-28.protonvpn.com |
| Singapore | | Singapore | SG#29 | sg-29.protonvpn.com |
| Singapore | | Singapore | SG#30 | sg-30.protonvpn.com |
| Singapore | | Singapore | SG#31 | sg-31.protonvpn.com |
| Singapore | | Singapore | SG#32 | sg-32.protonvpn.com |
| Singapore | | Singapore | SG#33 | sg-33.protonvpn.com |
| Singapore | | Singapore | SG#34 | sg-34.protonvpn.com |
| Singapore | | Singapore | SG#35 | sg-35.protonvpn.com |
| Singapore | | Singapore | SG#36 | sg-36.protonvpn.com |
| Singapore | | Singapore | SG#37 | sg-37.protonvpn.com |
| Singapore | | Singapore | SG#38 | sg-38.protonvpn.com |
| Singapore | | Singapore | SG#39 | sg-39.protonvpn.com |
| Singapore | | Singapore | SG#40 | sg-40.protonvpn.com |
| Singapore | | Singapore | SG#41 | sg-41.protonvpn.com |
| Singapore | | Singapore | SG#42 | sg-42.protonvpn.com |
| Singapore | | Singapore | SG#43 | sg-43.protonvpn.com |
| Singapore | | Singapore | SG#44 | sg-44.protonvpn.com |
| Singapore | | Singapore | SG#45 | sg-45.protonvpn.com |
| Singapore | | Singapore | SG#46 | sg-46.protonvpn.com |
| Singapore | | Singapore | SG#47 | sg-47.protonvpn.com |
| Singapore | | Singapore | SG#48 | sg-48.protonvpn.com |
| Singapore | | Singapore | SG#49 | sg-49.protonvpn.com |
| Singapore | | Singapore | SG#50 | sg-50.protonvpn.com |
| Singapore | | Singapore | SG#51 | sg-51.protonvpn.com |
| Singapore | | Singapore | SG#52 | sg-52.protonvpn.com |
| Singapore | | Singapore | SG#57 | sg-57.protonvpn.com |
| Singapore | | Singapore | SG#58 | sg-58.protonvpn.com |
| Singapore | | Singapore | SG#59 | sg-59.protonvpn.com |
| Singapore | | Singapore | SG#60 | sg-60.protonvpn.com |
| Singapore | | Singapore | SG#61 | sg-61.protonvpn.com |
| Singapore | | Singapore | SG#62 | sg-62.protonvpn.com |
| Singapore | | Singapore | SG#63 | sg-63.protonvpn.com |
| Singapore | | Singapore | SG#64 | sg-64.protonvpn.com |
| Singapore | | Singapore | SG#65 | sg-65.protonvpn.com |
| Singapore | | Singapore | SG#66 | sg-66.protonvpn.com |
| Singapore | | Singapore | SG#67 | sg-67.protonvpn.com |
| Singapore | | Singapore | SG#68 | sg-68.protonvpn.com |
| Slovakia | | | CH-SK#1 | ch-sk-01a.protonvpn.com |
| Slovakia | | | CH-SK#1 | ch-sk-01b.protonvpn.com |
| Slovakia | | Bratislava | SK#1 | sk-01.protonvpn.com |
| Slovakia | | Bratislava | SK#2 | sk-02.protonvpn.com |
| Slovakia | | Bratislava | SK#3 | sk-03.protonvpn.com |
| Slovakia | | Bratislava | SK#4 | sk-04.protonvpn.com |
| Slovakia | | Bratislava | SK#5 | sk-05.protonvpn.com |
| Slovakia | | Bratislava | SK#6 | sk-06.protonvpn.com |
| Slovakia | | Bratislava | SK#7 | sk-07.protonvpn.com |
| Slovakia | | Bratislava | SK#8 | sk-08.protonvpn.com |
| Slovenia | | | CH-SI#1 | ch-si-01a.protonvpn.com |
| Slovenia | | Ljubljana | SI#1 | si-01.protonvpn.com |
| Slovenia | | Ljubljana | SI#2 | si-02.protonvpn.com |
| Slovenia | | Ljubljana | SI#3 | si-03.protonvpn.com |
| Slovenia | | Ljubljana | SI#4 | si-04.protonvpn.com |
| Slovenia | | Ljubljana | SI#5 | si-05.protonvpn.com |
| Slovenia | | Ljubljana | SI#6 | si-06.protonvpn.com |
| Slovenia | | Ljubljana | SI#7 | si-07.protonvpn.com |
| Slovenia | | Ljubljana | SI#8 | si-08.protonvpn.com |
| South Africa | | | CH-ZA#1 | ch-za-01d.protonvpn.com |
| South Africa | | | SE-ZA#1 | se-za-01d.protonvpn.com |
| South Africa | | Johannesburg | ZA#10 | za-10.protonvpn.com |
| South Africa | | Johannesburg | ZA#11 | za-11.protonvpn.com |
| South Africa | | Johannesburg | ZA#12 | za-12.protonvpn.com |
| South Africa | | Johannesburg | ZA#5 | za-05.protonvpn.com |
| South Africa | | Johannesburg | ZA#6 | za-06.protonvpn.com |
| South Africa | | Johannesburg | ZA#7 | za-07.protonvpn.com |
| South Africa | | Johannesburg | ZA#8 | za-08.protonvpn.com |
| South Africa | | Johannesburg | ZA#9 | za-09.protonvpn.com |
| Spain | | | CH-ES#1 | ch-es-01a.protonvpn.com |
| Spain | | | IS-ES#1 | is-es-01a.protonvpn.com |
| Spain | | | IS-ES#1 | is-es-01b.protonvpn.com |
| Spain | | | IS-ES#1 | is-es-01c.protonvpn.com |
| Spain | | | IS-ES#1 | is-es-01d.protonvpn.com |
| Spain | | Madrid | ES#10 | es-10.protonvpn.com |
| Spain | | Madrid | ES#11 | es-11.protonvpn.com |
| Spain | | Madrid | ES#12 | es-12.protonvpn.com |
| Spain | | Madrid | ES#13 | es-13.protonvpn.com |
| Spain | | Madrid | ES#14 | es-14.protonvpn.com |
| Spain | | Madrid | ES#15 | es-15.protonvpn.com |
| Spain | | Madrid | ES#16 | es-16.protonvpn.com |
| Spain | | Madrid | ES#17 | es-17.protonvpn.com |
| Spain | | Madrid | ES#18 | es-18.protonvpn.com |
| Spain | | Madrid | ES#19 | es-19.protonvpn.com |
| Spain | | Madrid | ES#20 | es-20.protonvpn.com |
| Spain | | Madrid | ES#21 | es-21.protonvpn.com |
| Spain | | Madrid | ES#22 | es-22.protonvpn.com |
| Spain | | Madrid | ES#23 | es-23.protonvpn.com |
| Spain | | Madrid | ES#24 | es-24.protonvpn.com |
| Spain | | Madrid | ES#5 | es-05.protonvpn.com |
| Spain | | Madrid | ES#6 | es-06.protonvpn.com |
| Spain | | Madrid | ES#7 | es-07.protonvpn.com |
| Spain | | Madrid | ES#8 | es-08.protonvpn.com |
| Spain | | Madrid | ES#9 | es-09.protonvpn.com |
| Sweden | | Stockholm | SE#1 | se-01.protonvpn.com |
| Sweden | | Stockholm | SE#10 | se-10.protonvpn.com |
| Sweden | | Stockholm | SE#11 | se-11.protonvpn.com |
| Sweden | | Stockholm | SE#12 | se-12.protonvpn.com |
| Sweden | | Stockholm | SE#13 | se-13.protonvpn.com |
| Sweden | | Stockholm | SE#14 | se-14.protonvpn.com |
| Sweden | | Stockholm | SE#15 | se-15.protonvpn.com |
| Sweden | | Stockholm | SE#16 | se-16.protonvpn.com |
| Sweden | | Stockholm | SE#2 | se-02.protonvpn.com |
| Sweden | | Stockholm | SE#3 | se-03.protonvpn.com |
| Sweden | | Stockholm | SE#4 | se-04.protonvpn.com |
| Sweden | | Stockholm | SE#5 | se-05.protonvpn.com |
| Sweden | | Stockholm | SE#6 | se-06.protonvpn.com |
| Sweden | | Stockholm | SE#7 | se-07.protonvpn.com |
| Sweden | | Stockholm | SE#8 | se-08.protonvpn.com |
| Sweden | | Stockholm | SE#9 | se-09.protonvpn.com |
| Switzerland | | Zurich | CH#10 | ch-10.protonvpn.com |
| Switzerland | | Zurich | CH#11 | ch-11.protonvpn.com |
| Switzerland | | Zurich | CH#12 | ch-12.protonvpn.com |
| Switzerland | | Zurich | CH#13 | ch-13.protonvpn.com |
| Switzerland | | Zurich | CH#5 | ch-05.protonvpn.com |
| Switzerland | | Zurich | CH#6 | ch-06.protonvpn.com |
| Switzerland | | Zurich | CH#7 | ch-07.protonvpn.com |
| Switzerland | | Zurich | CH#8 | ch-08.protonvpn.com |
| Taiwan | | | CH-TW#1 | ch-tw-01a.protonvpn.com |
| Taiwan | | Taichung City | TW#13 | tw-13.protonvpn.com |
| Taiwan | | Taichung City | TW#14 | tw-14.protonvpn.com |
| Taiwan | | Taichung City | TW#15 | tw-15.protonvpn.com |
| Taiwan | | Taichung City | TW#16 | tw-16.protonvpn.com |
| Taiwan | | Taichung City | TW#17 | tw-17.protonvpn.com |
| Taiwan | | Taichung City | TW#18 | tw-18.protonvpn.com |
| Taiwan | | Taichung City | TW#19 | tw-19.protonvpn.com |
| Taiwan | | Taichung City | TW#20 | tw-20.protonvpn.com |
| Turkey | | | CH-TR#1 | ch-tr-01a.protonvpn.com |
| Turkey | | Istanbul | TR#10 | tr-10.protonvpn.com |
| Turkey | | Istanbul | TR#11 | tr-11.protonvpn.com |
| Turkey | | Istanbul | TR#12 | tr-12.protonvpn.com |
| Turkey | | Istanbul | TR#13 | tr-13.protonvpn.com |
| Turkey | | Istanbul | TR#14 | tr-14.protonvpn.com |
| Turkey | | Istanbul | TR#15 | tr-15.protonvpn.com |
| Turkey | | Istanbul | TR#16 | tr-16.protonvpn.com |
| Turkey | | Istanbul | TR#9 | tr-09.protonvpn.com |
| Ukraine | | | CH-UA#1 | ch-ua-01a.protonvpn.com |
| Ukraine | | Kyiv | UA#1 | ua-01.protonvpn.com |
| Ukraine | | Kyiv | UA#2 | ua-02.protonvpn.com |
| Ukraine | | Kyiv | UA#3 | ua-03.protonvpn.com |
| Ukraine | | Kyiv | UA#4 | ua-04.protonvpn.com |
| Ukraine | | Kyiv | UA#5 | ua-05.protonvpn.com |
| Ukraine | | Kyiv | UA#6 | ua-06.protonvpn.com |
| Ukraine | | Kyiv | UA#7 | ua-07.protonvpn.com |
| Ukraine | | Kyiv | UA#8 | ua-08.protonvpn.com |
| United Arab Emirates | | | CH-AE#1 | ch-ae-01a.protonvpn.com |
| United Arab Emirates | | | CH-AE#1 | ch-ae-01b.protonvpn.com |
| United Arab Emirates | | Dubai | AE#10 | ae-10.protonvpn.com |
| United Arab Emirates | | Dubai | AE#11 | ae-11.protonvpn.com |
| United Arab Emirates | | Dubai | AE#12 | ae-12.protonvpn.com |
| United Arab Emirates | | Dubai | AE#13 | ae-13.protonvpn.com |
| United Arab Emirates | | Dubai | AE#14 | ae-14.protonvpn.com |
| United Arab Emirates | | Dubai | AE#15 | ae-15.protonvpn.com |
| United Arab Emirates | | Dubai | AE#16 | ae-16.protonvpn.com |
| United Arab Emirates | | Dubai | AE#17 | ae-17.protonvpn.com |
| United Arab Emirates | | Dubai | AE#18 | ae-18.protonvpn.com |
| United Arab Emirates | | Dubai | AE#19 | ae-19.protonvpn.com |
| United Arab Emirates | | Dubai | AE#20 | ae-20.protonvpn.com |
| United Arab Emirates | | Dubai | AE#9 | ae-09.protonvpn.com |
| United Kingdom | | | CH-UK#1 | ch-uk-01a.protonvpn.com |
| United Kingdom | | | CH-UK#1 | ch-uk-01b.protonvpn.com |
| United Kingdom | | | CH-UK#1 | ch-uk-01c.protonvpn.com |
| United Kingdom | | | CH-UK#1 | ch-uk-01d.protonvpn.com |
| United Kingdom | | | CH-UK#1 | ch-uk-01h.protonvpn.com |
| United Kingdom | | | CH-UK#1 | ch-uk-01i.protonvpn.com |
| United Kingdom | | | IS-UK#1 | is-uk-01a.protonvpn.com |
| United Kingdom | | London | UK#25 | uk-25.protonvpn.com |
| United Kingdom | | London | UK#26 | uk-26.protonvpn.com |
| United Kingdom | | London | UK#27 | uk-27.protonvpn.com |
| United Kingdom | | London | UK#28 | uk-28.protonvpn.com |
| United Kingdom | | London | UK#29 | uk-29.protonvpn.com |
| United Kingdom | | London | UK#30 | uk-30.protonvpn.com |
| United Kingdom | | London | UK#31 | uk-31.protonvpn.com |
| United Kingdom | | London | UK#32 | uk-32.protonvpn.com |
| United Kingdom | | London | UK#33 | uk-33.protonvpn.com |
| United Kingdom | | London | UK#34 | uk-34.protonvpn.com |
| United Kingdom | | London | UK#35 | uk-35.protonvpn.com |
| United Kingdom | | London | UK#36 | uk-36.protonvpn.com |
| United Kingdom | | London | UK#41 | uk-41.protonvpn.com |
| United Kingdom | | London | UK#42 | uk-42.protonvpn.com |
| United Kingdom | | London | UK#43 | uk-43.protonvpn.com |
| United Kingdom | | London | UK#44 | uk-44.protonvpn.com |
| United Kingdom | | London | UK#45 | uk-45.protonvpn.com |
| United Kingdom | | London | UK#46 | uk-46.protonvpn.com |
| United Kingdom | | London | UK#47 | uk-47.protonvpn.com |
| United Kingdom | | London | UK#48 | uk-48.protonvpn.com |
| United Kingdom | | London | UK#49 | uk-49.protonvpn.com |
| United Kingdom | | London | UK#50 | uk-50.protonvpn.com |
| United Kingdom | | London | UK#51 | uk-51.protonvpn.com |
| United Kingdom | | London | UK#52 | uk-52.protonvpn.com |
| United Kingdom | | Manchester | UK#17 | uk-17.protonvpn.com |
| United Kingdom | | Manchester | UK#18 | uk-18.protonvpn.com |
| United Kingdom | | Manchester | UK#19 | uk-19.protonvpn.com |
| United Kingdom | | Manchester | UK#20 | uk-20.protonvpn.com |
| United Kingdom | | Manchester | UK#21 | uk-21.protonvpn.com |
| United Kingdom | | Manchester | UK#22 | uk-22.protonvpn.com |
| United Kingdom | | Manchester | UK#23 | uk-23.protonvpn.com |
| United Kingdom | | Manchester | UK#24 | uk-24.protonvpn.com |
| United Kingdom | | Manchester | UK#37 | uk-37.protonvpn.com |
| United Kingdom | | Manchester | UK#38 | uk-38.protonvpn.com |
| United Kingdom | | Manchester | UK#39 | uk-39.protonvpn.com |
| United Kingdom | | Manchester | UK#40 | uk-40.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01a.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01b.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01c.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01d.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01e.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01f.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01g.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01h.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01i.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01j.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01k.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01l.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01m.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01o.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01p.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01q.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01r.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01s.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01t.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01u.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01v.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01w.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01x.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01y.protonvpn.com |
| United States | | | CH-US#1 | ch-us-01z.protonvpn.com |
| United States | | | CH-US#1 | ch-us-02a.protonvpn.com |
| United States | | | CH-US#1 | ch-us-02b.protonvpn.com |
| United States | | | CH-US#1 | ch-us-02c.protonvpn.com |
| United States | | | CH-US#1 | ch-us-02d.protonvpn.com |
| United States | | | CH-US#1 | ch-us-02e.protonvpn.com |
| United States | | | CH-US#1 | ch-us-02f.protonvpn.com |
| United States | | | CH-US#1 | ch-us-02g.protonvpn.com |
| United States | | | IS-US#1 | is-us-01a.protonvpn.com |
| United States | | | IS-US#1 | is-us-01b.protonvpn.com |
| United States | | | IS-US#1 | is-us-01e.protonvpn.com |
| United States | | | IS-US#1 | is-us-01f.protonvpn.com |
| United States | | | IS-US#1 | is-us-01g.protonvpn.com |
| United States | | | IS-US#1 | is-us-01h.protonvpn.com |
| United States | | | IS-US#1 | is-us-01i.protonvpn.com |
| United States | | | IS-US#1 | is-us-01j.protonvpn.com |
| United States | | | IS-US#1 | is-us-01k.protonvpn.com |
| United States | | | IS-US#1 | is-us-01l.protonvpn.com |
| United States | | | IS-US#1 | is-us-01m.protonvpn.com |
| United States | | | IS-US#1 | is-us-01n.protonvpn.com |
| United States | | | IS-US#1 | is-us-01o.protonvpn.com |
| United States | | | IS-US#1 | is-us-01p.protonvpn.com |
| United States | | | SE-US#1 | se-us-01a.protonvpn.com |
| United States | | | SE-US#1 | se-us-01b.protonvpn.com |
| United States | | | SE-US#1 | se-us-01c.protonvpn.com |
| United States | | | SE-US#1 | se-us-01d.protonvpn.com |
| United States | | | SE-US#1 | se-us-01e.protonvpn.com |
| United States | | | SE-US#1 | se-us-01f.protonvpn.com |
| United States | | | SE-US#1 | se-us-01g.protonvpn.com |
| United States | | | SE-US#1 | se-us-01h.protonvpn.com |
| United States | | | SE-US#1 | se-us-01i.protonvpn.com |
| United States | | | SE-US#1 | se-us-01j.protonvpn.com |
| United States | | | SE-US#1 | se-us-01k.protonvpn.com |
| United States | | | SE-US#1 | se-us-01m.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-04.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-04.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-04.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-05.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-05.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-06.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-06.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-07.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-07.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-07.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-08.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-08.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-08.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-14.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-14.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-14.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-45.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-45.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-45.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-45.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-62.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-62.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-62.protonvpn.com |
| United States | | | US-FREE#1 | lxc-us-62.protonvpn.com |
| United States | | | US-FREE#1 | us-ny-08.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-04.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-05.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-05.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-06.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-06.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-07.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-08.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-14.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-36.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-36.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-36.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-36.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-39.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-39.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-39.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-39.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-55.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-55.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-55.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-55.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-60.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-60.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-60.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-60.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-61.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-61.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-61.protonvpn.com |
| United States | | | US-FREE#2 | lxc-us-61.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-47.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-47.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-47.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-47.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-54.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-54.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-54.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-54.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-56.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-56.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-56.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-56.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-70.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-70.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-70.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-70.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-71.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-71.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-71.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-71.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-72.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-72.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-72.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-72.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-73.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-73.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-73.protonvpn.com |
| United States | | | US-FREE#3 | lxc-us-73.protonvpn.com |
| United States | | | US-FREE#4 | lxc-us-81.protonvpn.com |
| United States | | | US-FREE#4 | lxc-us-81.protonvpn.com |
| United States | | | US-FREE#4 | lxc-us-81.protonvpn.com |
| United States | | | US-FREE#4 | lxc-us-81.protonvpn.com |
| United States | | | US-FREE#4 | lxc-us-86.protonvpn.com |
| United States | | | US-FREE#4 | lxc-us-86.protonvpn.com |
| United States | | | US-FREE#4 | lxc-us-86.protonvpn.com |
| United States | | | US-FREE#4 | lxc-us-86.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-76.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-76.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-76.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-76.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-78.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-78.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-78.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-78.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-91.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-91.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-91.protonvpn.com |
| United States | | | US-FREE#5 | lxc-us-91.protonvpn.com |
| United States | | Atlanta | US-GA#1 | us-ga-01.protonvpn.com |
| United States | | Atlanta | US-GA#13 | us-ga-13.protonvpn.com |
| United States | | Atlanta | US-GA#14 | us-ga-14.protonvpn.com |
| United States | | Atlanta | US-GA#15 | us-ga-15.protonvpn.com |
| United States | | Atlanta | US-GA#16 | us-ga-16.protonvpn.com |
| United States | | Atlanta | US-GA#17 | us-ga-17.protonvpn.com |
| United States | | Atlanta | US-GA#18 | us-ga-18.protonvpn.com |
| United States | | Atlanta | US-GA#19 | us-ga-19.protonvpn.com |
| United States | | Atlanta | US-GA#2 | us-ga-02.protonvpn.com |
| United States | | Atlanta | US-GA#20 | us-ga-20.protonvpn.com |
| United States | | Atlanta | US-GA#21 | us-ga-21.protonvpn.com |
| United States | | Atlanta | US-GA#22 | us-ga-22.protonvpn.com |
| United States | | Atlanta | US-GA#23 | us-ga-23.protonvpn.com |
| United States | | Atlanta | US-GA#24 | us-ga-24.protonvpn.com |
| United States | | Atlanta | US-GA#25 | us-ga-25.protonvpn.com |
| United States | | Atlanta | US-GA#26 | us-ga-26.protonvpn.com |
| United States | | Atlanta | US-GA#27 | us-ga-27.protonvpn.com |
| United States | | Atlanta | US-GA#28 | us-ga-28.protonvpn.com |
| United States | | Atlanta | US-GA#3 | us-ga-03.protonvpn.com |
| United States | | Atlanta | US-GA#4 | us-ga-04.protonvpn.com |
| United States | | Chicago | US-IL#17 | us-il-17.protonvpn.com |
| United States | | Chicago | US-IL#18 | us-il-18.protonvpn.com |
| United States | | Chicago | US-IL#19 | us-il-19.protonvpn.com |
| United States | | Chicago | US-IL#20 | us-il-20.protonvpn.com |
| United States | | Chicago | US-IL#21 | us-il-21.protonvpn.com |
| United States | | Chicago | US-IL#22 | us-il-22.protonvpn.com |
| United States | | Chicago | US-IL#23 | us-il-23.protonvpn.com |
| United States | | Chicago | US-IL#24 | us-il-24.protonvpn.com |
| United States | | Chicago | US-IL#25 | us-il-25.protonvpn.com |
| United States | | Chicago | US-IL#26 | us-il-26.protonvpn.com |
| United States | | Chicago | US-IL#27 | us-il-27.protonvpn.com |
| United States | | Chicago | US-IL#28 | us-il-28.protonvpn.com |
| United States | | Chicago | US-IL#29 | us-il-29.protonvpn.com |
| United States | | Chicago | US-IL#30 | us-il-30.protonvpn.com |
| United States | | Chicago | US-IL#31 | us-il-31.protonvpn.com |
| United States | | Chicago | US-IL#32 | us-il-32.protonvpn.com |
| United States | | Chicago | US-IL#33 | us-il-33.protonvpn.com |
| United States | | Chicago | US-IL#34 | us-il-34.protonvpn.com |
| United States | | Chicago | US-IL#35 | us-il-35.protonvpn.com |
| United States | | Chicago | US-IL#36 | us-il-36.protonvpn.com |
| United States | | Chicago | US-IL#37 | us-il-37.protonvpn.com |
| United States | | Chicago | US-IL#38 | us-il-38.protonvpn.com |
| United States | | Chicago | US-IL#39 | us-il-39.protonvpn.com |
| United States | | Chicago | US-IL#40 | us-il-40.protonvpn.com |
| United States | | Chicago | US-IL#41 | us-il-41.protonvpn.com |
| United States | | Chicago | US-IL#42 | us-il-42.protonvpn.com |
| United States | | Chicago | US-IL#43 | us-il-43.protonvpn.com |
| United States | | Chicago | US-IL#44 | us-il-44.protonvpn.com |
| United States | | Dallas | US-TX#10 | us-tx-10.protonvpn.com |
| United States | | Dallas | US-TX#11 | us-tx-11.protonvpn.com |
| United States | | Dallas | US-TX#12 | us-tx-12.protonvpn.com |
| United States | | Dallas | US-TX#13 | us-tx-13.protonvpn.com |
| United States | | Dallas | US-TX#14 | us-tx-14.protonvpn.com |
| United States | | Dallas | US-TX#15 | us-tx-15.protonvpn.com |
| United States | | Dallas | US-TX#16 | us-tx-16.protonvpn.com |
| United States | | Dallas | US-TX#17 | us-tx-17.protonvpn.com |
| United States | | Dallas | US-TX#18 | us-tx-18.protonvpn.com |
| United States | | Dallas | US-TX#19 | us-tx-19.protonvpn.com |
| United States | | Dallas | US-TX#20 | us-tx-20.protonvpn.com |
| United States | | Dallas | US-TX#21 | us-tx-21.protonvpn.com |
| United States | | Dallas | US-TX#22 | us-tx-22.protonvpn.com |
| United States | | Dallas | US-TX#23 | us-tx-23.protonvpn.com |
| United States | | Dallas | US-TX#24 | us-tx-24.protonvpn.com |
| United States | | Dallas | US-TX#25 | us-tx-25.protonvpn.com |
| United States | | Dallas | US-TX#26 | us-tx-26.protonvpn.com |
| United States | | Dallas | US-TX#27 | us-tx-27.protonvpn.com |
| United States | | Dallas | US-TX#28 | us-tx-28.protonvpn.com |
| United States | | Dallas | US-TX#5 | us-tx-05.protonvpn.com |
| United States | | Dallas | US-TX#6 | us-tx-06.protonvpn.com |
| United States | | Dallas | US-TX#7 | us-tx-07.protonvpn.com |
| United States | | Dallas | US-TX#8 | us-tx-08.protonvpn.com |
| United States | | Dallas | US-TX#9 | us-tx-09.protonvpn.com |
| United States | | Denver | US-CO#1 | us-co-01.protonvpn.com |
| United States | | Denver | US-CO#10 | us-co-10.protonvpn.com |
| United States | | Denver | US-CO#11 | us-co-11.protonvpn.com |
| United States | | Denver | US-CO#12 | us-co-12.protonvpn.com |
| United States | | Denver | US-CO#13 | us-co-13.protonvpn.com |
| United States | | Denver | US-CO#14 | us-co-14.protonvpn.com |
| United States | | Denver | US-CO#15 | us-co-15.protonvpn.com |
| United States | | Denver | US-CO#16 | us-co-16.protonvpn.com |
| United States | | Denver | US-CO#17 | us-co-17.protonvpn.com |
| United States | | Denver | US-CO#18 | us-co-18.protonvpn.com |
| United States | | Denver | US-CO#19 | us-co-19.protonvpn.com |
| United States | | Denver | US-CO#2 | us-co-02.protonvpn.com |
| United States | | Denver | US-CO#20 | us-co-20.protonvpn.com |
| United States | | Denver | US-CO#3 | us-co-03.protonvpn.com |
| United States | | Denver | US-CO#4 | us-co-04.protonvpn.com |
| United States | | Denver | US-CO#5 | us-co-05.protonvpn.com |
| United States | | Denver | US-CO#6 | us-co-06.protonvpn.com |
| United States | | Denver | US-CO#7 | us-co-07.protonvpn.com |
| United States | | Denver | US-CO#8 | us-co-08.protonvpn.com |
| United States | | Denver | US-CO#9 | us-co-09.protonvpn.com |
| United States | | Los Angeles | US-CA#17 | us-ca-17.protonvpn.com |
| United States | | Los Angeles | US-CA#18 | us-ca-18.protonvpn.com |
| United States | | Los Angeles | US-CA#19 | us-ca-19.protonvpn.com |
| United States | | Los Angeles | US-CA#20 | us-ca-20.protonvpn.com |
| United States | | Los Angeles | US-CA#21 | us-ca-21.protonvpn.com |
| United States | | Los Angeles | US-CA#22 | us-ca-22.protonvpn.com |
| United States | | Los Angeles | US-CA#23 | us-ca-23.protonvpn.com |
| United States | | Los Angeles | US-CA#24 | us-ca-24.protonvpn.com |
| United States | | Los Angeles | US-CA#25 | us-ca-25.protonvpn.com |
| United States | | Los Angeles | US-CA#26 | us-ca-26.protonvpn.com |
| United States | | Los Angeles | US-CA#27 | us-ca-27.protonvpn.com |
| United States | | Los Angeles | US-CA#28 | us-ca-28.protonvpn.com |
| United States | | Los Angeles | US-CA#29 | us-ca-29.protonvpn.com |
| United States | | Los Angeles | US-CA#30 | us-ca-30.protonvpn.com |
| United States | | Los Angeles | US-CA#31 | us-ca-31.protonvpn.com |
| United States | | Los Angeles | US-CA#32 | us-ca-32.protonvpn.com |
| United States | | Los Angeles | US-CA#33 | us-ca-33.protonvpn.com |
| United States | | Los Angeles | US-CA#34 | us-ca-34.protonvpn.com |
| United States | | Los Angeles | US-CA#35 | us-ca-35.protonvpn.com |
| United States | | Los Angeles | US-CA#36 | us-ca-36.protonvpn.com |
| United States | | Los Angeles | US-CA#37 | us-ca-37.protonvpn.com |
| United States | | Los Angeles | US-CA#38 | us-ca-38.protonvpn.com |
| United States | | Los Angeles | US-CA#39 | us-ca-39.protonvpn.com |
| United States | | Los Angeles | US-CA#40 | us-ca-40.protonvpn.com |
| United States | | Los Angeles | US-CA#41 | us-ca-41.protonvpn.com |
| United States | | Los Angeles | US-CA#42 | us-ca-42.protonvpn.com |
| United States | | Los Angeles | US-CA#43 | us-ca-43.protonvpn.com |
| United States | | Los Angeles | US-CA#44 | us-ca-44.protonvpn.com |
| United States | | Los Angeles | US-CA#45 | us-ca-45.protonvpn.com |
| United States | | Los Angeles | US-CA#46 | us-ca-46.protonvpn.com |
| United States | | Los Angeles | US-CA#47 | us-ca-47.protonvpn.com |
| United States | | Los Angeles | US-CA#48 | us-ca-48.protonvpn.com |
| United States | | Los Angeles | US-CA#49 | us-ca-49.protonvpn.com |
| United States | | Los Angeles | US-CA#50 | us-ca-50.protonvpn.com |
| United States | | Los Angeles | US-CA#51 | us-ca-51.protonvpn.com |
| United States | | Los Angeles | US-CA#52 | us-ca-52.protonvpn.com |
| United States | | Los Angeles | US-CA#53 | us-ca-53.protonvpn.com |
| United States | | Los Angeles | US-CA#54 | us-ca-54.protonvpn.com |
| United States | | Los Angeles | US-CA#55 | us-ca-55.protonvpn.com |
| United States | | Los Angeles | US-CA#56 | us-ca-56.protonvpn.com |
| United States | | Los Angeles | US-CA#57 | us-ca-57.protonvpn.com |
| United States | | Los Angeles | US-CA#58 | us-ca-58.protonvpn.com |
| United States | | Los Angeles | US-CA#59 | us-ca-59.protonvpn.com |
| United States | | Los Angeles | US-CA#60 | us-ca-60.protonvpn.com |
| United States | | Los Angeles | US-CA#61 | us-ca-61.protonvpn.com |
| United States | | Los Angeles | US-CA#62 | us-ca-62.protonvpn.com |
| United States | | Los Angeles | US-CA#63 | us-ca-63.protonvpn.com |
| United States | | Los Angeles | US-CA#64 | us-ca-64.protonvpn.com |
| United States | | Los Angeles | US-CA#65 | us-ca-65.protonvpn.com |
| United States | | Los Angeles | US-CA#66 | us-ca-66.protonvpn.com |
| United States | | Los Angeles | US-CA#67 | us-ca-67.protonvpn.com |
| United States | | Los Angeles | US-CA#68 | us-ca-68.protonvpn.com |
| United States | | Los Angeles | US-CA#69 | us-ca-69.protonvpn.com |
| United States | | Los Angeles | US-CA#70 | us-ca-70.protonvpn.com |
| United States | | Los Angeles | US-CA#71 | us-ca-71.protonvpn.com |
| United States | | Los Angeles | US-CA#72 | us-ca-72.protonvpn.com |
| United States | | Manassas | US-VA#10 | us-va-10.protonvpn.com |
| United States | | Manassas | US-VA#11 | us-va-11.protonvpn.com |
| United States | | Manassas | US-VA#12 | us-va-12.protonvpn.com |
| United States | | Manassas | US-VA#13 | us-va-13.protonvpn.com |
| United States | | Miami | US-FL#1 | us-fl-01.protonvpn.com |
| United States | | Miami | US-FL#10 | us-fl-10.protonvpn.com |
| United States | | Miami | US-FL#11 | us-fl-11.protonvpn.com |
| United States | | Miami | US-FL#12 | us-fl-12.protonvpn.com |
| United States | | Miami | US-FL#13 | us-fl-13.protonvpn.com |
| United States | | Miami | US-FL#14 | us-fl-14.protonvpn.com |
| United States | | Miami | US-FL#15 | us-fl-15.protonvpn.com |
| United States | | Miami | US-FL#16 | us-fl-16.protonvpn.com |
| United States | | Miami | US-FL#17 | us-fl-17.protonvpn.com |
| United States | | Miami | US-FL#18 | us-fl-18.protonvpn.com |
| United States | | Miami | US-FL#19 | us-fl-19.protonvpn.com |
| United States | | Miami | US-FL#2 | us-fl-02.protonvpn.com |
| United States | | Miami | US-FL#20 | us-fl-20.protonvpn.com |
| United States | | Miami | US-FL#21 | us-fl-21.protonvpn.com |
| United States | | Miami | US-FL#22 | us-fl-22.protonvpn.com |
| United States | | Miami | US-FL#23 | us-fl-23.protonvpn.com |
| United States | | Miami | US-FL#24 | us-fl-24.protonvpn.com |
| United States | | Miami | US-FL#25 | us-fl-25.protonvpn.com |
| United States | | Miami | US-FL#26 | us-fl-26.protonvpn.com |
| United States | | Miami | US-FL#27 | us-fl-27.protonvpn.com |
| United States | | Miami | US-FL#28 | us-fl-28.protonvpn.com |
| United States | | Miami | US-FL#29 | us-fl-29.protonvpn.com |
| United States | | Miami | US-FL#3 | us-fl-03.protonvpn.com |
| United States | | Miami | US-FL#30 | us-fl-30.protonvpn.com |
| United States | | Miami | US-FL#31 | us-fl-31.protonvpn.com |
| United States | | Miami | US-FL#32 | us-fl-32.protonvpn.com |
| United States | | Miami | US-FL#33 | us-fl-33.protonvpn.com |
| United States | | Miami | US-FL#34 | us-fl-34.protonvpn.com |
| United States | | Miami | US-FL#35 | us-fl-35.protonvpn.com |
| United States | | Miami | US-FL#36 | us-fl-36.protonvpn.com |
| United States | | Miami | US-FL#37 | us-fl-37.protonvpn.com |
| United States | | Miami | US-FL#38 | us-fl-38.protonvpn.com |
| United States | | Miami | US-FL#39 | us-fl-39.protonvpn.com |
| United States | | Miami | US-FL#4 | us-fl-04.protonvpn.com |
| United States | | Miami | US-FL#40 | us-fl-40.protonvpn.com |
| United States | | Miami | US-FL#41 | us-fl-41.protonvpn.com |
| United States | | Miami | US-FL#42 | us-fl-42.protonvpn.com |
| United States | | Miami | US-FL#43 | us-fl-43.protonvpn.com |
| United States | | Miami | US-FL#44 | us-fl-44.protonvpn.com |
| United States | | Miami | US-FL#45 | us-fl-45.protonvpn.com |
| United States | | Miami | US-FL#46 | us-fl-46.protonvpn.com |
| United States | | Miami | US-FL#47 | us-fl-47.protonvpn.com |
| United States | | Miami | US-FL#48 | us-fl-48.protonvpn.com |
| United States | | Miami | US-FL#49 | us-fl-49.protonvpn.com |
| United States | | Miami | US-FL#5 | us-fl-05.protonvpn.com |
| United States | | Miami | US-FL#50 | us-fl-50.protonvpn.com |
| United States | | Miami | US-FL#51 | us-fl-51.protonvpn.com |
| United States | | Miami | US-FL#52 | us-fl-52.protonvpn.com |
| United States | | Miami | US-FL#6 | us-fl-06.protonvpn.com |
| United States | | Miami | US-FL#7 | us-fl-07.protonvpn.com |
| United States | | Miami | US-FL#8 | us-fl-08.protonvpn.com |
| United States | | Miami | US-FL#9 | us-fl-09.protonvpn.com |
| United States | | New York City | US-NY#10 | us-ny-10.protonvpn.com |
| United States | | New York City | US-NY#11 | us-ny-11.protonvpn.com |
| United States | | New York City | US-NY#12 | us-ny-12.protonvpn.com |
| United States | | New York City | US-NY#13 | us-ny-13.protonvpn.com |
| United States | | New York City | US-NY#14 | us-ny-14.protonvpn.com |
| United States | | New York City | US-NY#15 | us-ny-15.protonvpn.com |
| United States | | New York City | US-NY#16 | us-ny-16.protonvpn.com |
| United States | | New York City | US-NY#17 | us-ny-17.protonvpn.com |
| United States | | New York City | US-NY#18 | us-ny-18.protonvpn.com |
| United States | | New York City | US-NY#19 | us-ny-19.protonvpn.com |
| United States | | New York City | US-NY#20 | us-ny-20.protonvpn.com |
| United States | | New York City | US-NY#21 | us-ny-21.protonvpn.com |
| United States | | New York City | US-NY#22 | us-ny-22.protonvpn.com |
| United States | | New York City | US-NY#23 | us-ny-23.protonvpn.com |
| United States | | New York City | US-NY#24 | us-ny-24.protonvpn.com |
| United States | | New York City | US-NY#25 | us-ny-25.protonvpn.com |
| United States | | New York City | US-NY#26 | us-ny-26.protonvpn.com |
| United States | | New York City | US-NY#27 | us-ny-27.protonvpn.com |
| United States | | New York City | US-NY#28 | us-ny-28.protonvpn.com |
| United States | | New York City | US-NY#29 | us-ny-29.protonvpn.com |
| United States | | New York City | US-NY#30 | us-ny-30.protonvpn.com |
| United States | | New York City | US-NY#31 | us-ny-31.protonvpn.com |
| United States | | New York City | US-NY#32 | us-ny-32.protonvpn.com |
| United States | | New York City | US-NY#33 | us-ny-33.protonvpn.com |
| United States | | New York City | US-NY#34 | us-ny-34.protonvpn.com |
| United States | | New York City | US-NY#35 | us-ny-35.protonvpn.com |
| United States | | New York City | US-NY#36 | us-ny-36.protonvpn.com |
| United States | | New York City | US-NY#37 | us-ny-37.protonvpn.com |
| United States | | New York City | US-NY#38 | us-ny-38.protonvpn.com |
| United States | | New York City | US-NY#39 | us-ny-39.protonvpn.com |
| United States | | New York City | US-NY#40 | us-ny-40.protonvpn.com |
| United States | | New York City | US-NY#41 | us-ny-41.protonvpn.com |
| United States | | New York City | US-NY#42 | us-ny-42.protonvpn.com |
| United States | | New York City | US-NY#43 | us-ny-43.protonvpn.com |
| United States | | New York City | US-NY#44 | us-ny-44.protonvpn.com |
| United States | | New York City | US-NY#45 | us-ny-45.protonvpn.com |
| United States | | New York City | US-NY#46 | us-ny-46.protonvpn.com |
| United States | | New York City | US-NY#47 | us-ny-47.protonvpn.com |
| United States | | New York City | US-NY#48 | us-ny-48.protonvpn.com |
| United States | | New York City | US-NY#49 | us-ny-49.protonvpn.com |
| United States | | New York City | US-NY#5 | us-ny-05.protonvpn.com |
| United States | | New York City | US-NY#50 | us-ny-50.protonvpn.com |
| United States | | New York City | US-NY#51 | us-ny-51.protonvpn.com |
| United States | | New York City | US-NY#52 | us-ny-52.protonvpn.com |
| United States | | New York City | US-NY#53 | us-ny-53.protonvpn.com |
| United States | | New York City | US-NY#54 | us-ny-54.protonvpn.com |
| United States | | New York City | US-NY#55 | us-ny-55.protonvpn.com |
| United States | | New York City | US-NY#56 | us-ny-56.protonvpn.com |
| United States | | New York City | US-NY#57 | us-ny-57.protonvpn.com |
| United States | | New York City | US-NY#58 | us-ny-58.protonvpn.com |
| United States | | New York City | US-NY#59 | us-ny-59.protonvpn.com |
| United States | | New York City | US-NY#6 | us-ny-06.protonvpn.com |
| United States | | New York City | US-NY#60 | us-ny-60.protonvpn.com |
| United States | | New York City | US-NY#7 | us-ny-07.protonvpn.com |
| United States | | New York City | US-NY#8 | us-ny-08.protonvpn.com |
| United States | | New York City | US-NY#9 | us-ny-09.protonvpn.com |
| United States | | Phoenix | US-AZ#1 | us-az-01.protonvpn.com |
| United States | | Phoenix | US-AZ#2 | us-az-02.protonvpn.com |
| United States | | Phoenix | US-AZ#3 | us-az-03.protonvpn.com |
| United States | | Phoenix | US-AZ#4 | us-az-04.protonvpn.com |
| United States | | Phoenix | US-AZ#5 | us-az-05.protonvpn.com |
| United States | | Phoenix | US-AZ#6 | us-az-06.protonvpn.com |
| United States | | Phoenix | US-AZ#7 | us-az-07.protonvpn.com |
| United States | | Phoenix | US-AZ#8 | us-az-08.protonvpn.com |
| United States | | Salt Lake City | US-UT#25 | us-ut-25.protonvpn.com |
| United States | | Salt Lake City | US-UT#26 | us-ut-26.protonvpn.com |
| United States | | Salt Lake City | US-UT#27 | us-ut-27.protonvpn.com |
| United States | | Salt Lake City | US-UT#28 | us-ut-28.protonvpn.com |
| United States | | Salt Lake City | US-UT#29 | us-ut-29.protonvpn.com |
| United States | | Salt Lake City | US-UT#30 | us-ut-30.protonvpn.com |
| United States | | Salt Lake City | US-UT#31 | us-ut-31.protonvpn.com |
| United States | | Salt Lake City | US-UT#32 | us-ut-32.protonvpn.com |
| United States | | Salt Lake City | US-UT#33 | us-ut-33.protonvpn.com |
| United States | | Salt Lake City | US-UT#34 | us-ut-34.protonvpn.com |
| United States | | Salt Lake City | US-UT#35 | us-ut-35.protonvpn.com |
| United States | | Salt Lake City | US-UT#36 | us-ut-36.protonvpn.com |
| United States | | San Jose | US-CA#73 | us-ca-73.protonvpn.com |
| United States | | San Jose | US-CA#74 | us-ca-74.protonvpn.com |
| United States | | San Jose | US-CA#75 | us-ca-75.protonvpn.com |
| United States | | San Jose | US-CA#76 | us-ca-76.protonvpn.com |
| United States | | Seattle | US-WA#10 | us-wa-10.protonvpn.com |
| United States | | Seattle | US-WA#11 | us-wa-11.protonvpn.com |
| United States | | Seattle | US-WA#12 | us-wa-12.protonvpn.com |
| United States | | Seattle | US-WA#13 | us-wa-13.protonvpn.com |
| United States | | Seattle | US-WA#14 | us-wa-14.protonvpn.com |
| United States | | Seattle | US-WA#15 | us-wa-15.protonvpn.com |
| United States | | Seattle | US-WA#16 | us-wa-16.protonvpn.com |
| United States | | Seattle | US-WA#17 | us-wa-17.protonvpn.com |
| United States | | Seattle | US-WA#18 | us-wa-18.protonvpn.com |
| United States | | Seattle | US-WA#19 | us-wa-19.protonvpn.com |
| United States | | Seattle | US-WA#20 | us-wa-20.protonvpn.com |
| United States | | Seattle | US-WA#9 | us-wa-09.protonvpn.com |
| United States | | Secaucus | US-NJ#13 | us-nj-13.protonvpn.com |
| United States | | Secaucus | US-NJ#14 | us-nj-14.protonvpn.com |
| United States | | Secaucus | US-NJ#15 | us-nj-15.protonvpn.com |
| United States | | Secaucus | US-NJ#16 | us-nj-16.protonvpn.com |
| United States | Midwest | Chicago | US-IL#13 | us-il-13.protonvpn.com |
| United States | Midwest | Chicago | US-IL#14 | us-il-14.protonvpn.com |
| United States | Midwest | Chicago | US-IL#15 | us-il-15.protonvpn.com |
| United States | Midwest | Chicago | US-IL#16 | us-il-16.protonvpn.com |
| United States | Northeast | Secaucus | US-NJ#10 | us-nj-10.protonvpn.com |
| United States | Northeast | Secaucus | US-NJ#11 | us-nj-11.protonvpn.com |
| United States | Northeast | Secaucus | US-NJ#12 | us-nj-12.protonvpn.com |
| United States | Northeast | Secaucus | US-NJ#5 | us-nj-05.protonvpn.com |
| United States | Northeast | Secaucus | US-NJ#6 | us-nj-06.protonvpn.com |
| United States | Northeast | Secaucus | US-NJ#7 | us-nj-07.protonvpn.com |
| United States | Northeast | Secaucus | US-NJ#8 | us-nj-08.protonvpn.com |
| United States | Northeast | Secaucus | US-NJ#9 | us-nj-09.protonvpn.com |
| United States | South | Manassas | US-VA#1 | us-va-01.protonvpn.com |
| United States | South | Manassas | US-VA#2 | us-va-02.protonvpn.com |
| United States | South | Manassas | US-VA#3 | us-va-03.protonvpn.com |
| United States | South | Manassas | US-VA#4 | us-va-04.protonvpn.com |
| United States | West | Los Angeles | US-CA#13 | us-ca-13.protonvpn.com |
| United States | West | Los Angeles | US-CA#14 | us-ca-14.protonvpn.com |
| United States | West | Los Angeles | US-CA#15 | us-ca-15.protonvpn.com |
| United States | West | Los Angeles | US-CA#16 | us-ca-16.protonvpn.com |
| United States | West | San Jose | US-CA#1 | us-ca-01.protonvpn.com |
| United States | West | San Jose | US-CA#2 | us-ca-02.protonvpn.com |
| United States | West | San Jose | US-CA#3 | us-ca-03.protonvpn.com |
| United States | West | San Jose | US-CA#4 | us-ca-04.protonvpn.com |
