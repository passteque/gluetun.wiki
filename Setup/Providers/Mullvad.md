## TLDR

```sh
# OpenVPN
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=mullvad \
-e VPN_TYPE=openvpn -e OPENVPN_USER=1355131650462193 \
-e CITY=amsterdam qmcgaw/gluetun
```

```sh
# Wireguard
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=mullvad \
-e VPN_TYPE=wireguard \
-e WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU= \
-e WIREGUARD_ADDRESS="10.64.222.21/32" \
-e CITY=amsterdam qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPNSP=mullvad
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU=
      - WIREGUARD_ADDRESS=10.64.222.21/32
      - CITY=Amsterdam
```

## Required environment variables

- `VPNSP=mullvad`

### OpenVPN only

- `OPENVPN_USER` which is your Mullvad user ID.

### Wireguard only

- `WIREGUARD_PRIVATE_KEY` is your 32 bytes key in base64 format. Note this is specific by user and the same for all servers.
- `WIREGUARD_ADDRESS` is your IP network interface address in the format `xx.xx.xx.xx/xx`. Note this is specific by user and the same for all servers.

## Optional environment variables

- `COUNTRY`: Comma separated list of [countries](#Servers)
- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)
- `ISP`: Comma separated list of [ISPs](#Servers)
- `OWNED`: If the VPN server is owned by Mullvad. It defaults to `no`, meaning it includes all servers. It can be set to `yes`. |
- `OPENVPN_PORT`: Custom OpenVPN server endpoint port to use
  - For TCP: `80`, `443` or `1401`
  - For UDP: `53`, `1194`, `1195`, `1196`, `1197`, `1300`, `1301`, `1302`, `1303` or `1400`
  - It defaults to `443` for TCP and `1194` for UDP
- `WIREGUARD_ENDPOINT_PORT`: Custom Wireguard server endpoint port to use

## VPN Port forwarding

1. Log in your Mullvad account at [https://mullvad.net/en/account](https://mullvad.net/en/account)
1. Obtain a port from [https://mullvad.net/en/account/#/ports](https://mullvad.net/en/account/#/ports)
1. Add the port to the environment variable `FIREWALL_VPN_INPUT_PORTS`

## IPv6 tunneling with OpenVPN

By default, IPv6 is just blocked by the firewall in gluetun.

If you want to tunnel IPv6 with Mullvad using OpenVPN:

1. Ensure your Kernel has IPv6

    ```sh
    lsmod | grep ipv6
    ```

    Should show something.
1. Set the environment variable `OPENVPN_IPV6` to `on`
1. Enable IPv6 in Docker for this container:
    - For a Docker run command, add the flag `--sysctl net.ipv6.conf.all.disable_ipv6=0` (or `--sysctl net.ipv6.conf.all.disable=0` on some systems)
    - For docker-compose.yml files, add this to your `gluetun` config block:

        ```yml
            sysctls:
              - net.ipv6.conf.all.disable_ipv6=0
        ```

1. Start the container

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | City | Hostname | ISP | Owned |
| --- | --- | --- | --- | --- |
| Albania | Tirana | `al-tia-001` | iRegister | [ ] |
| Australia | Adelaide | `au-adl-001` | Intergrid | [ ] |
| Australia | Brisbane | `au-bne-001` | Intergrid | [ ] |
| Australia | Canberra | `au-cbr-001` | Intergrid | [ ] |
| Australia | Melbourne | `au-mel-002` | Intergrid | [ ] |
| Australia | Melbourne | `au-mel-003` | Intergrid | [ ] |
| Australia | Melbourne | `au-mel-004` | Intergrid | [ ] |
| Australia | Perth | `au-per-001` | Intergrid | [ ] |
| Australia | Sydney | `au-syd-001` | Intergrid | [ ] |
| Australia | Sydney | `au-syd-002` | Intergrid | [ ] |
| Australia | Sydney | `au-syd-003` | Intergrid | [ ] |
| Australia | Sydney | `au-syd-203` | M247 | [ ] |
| Australia | Sydney | `au-syd-204` | M247 | [ ] |
| Austria | Vienna | `at-vie-101` | M247 | [ ] |
| Austria | Vienna | `at-vie-102` | M247 | [ ] |
| Austria | Vienna | `at-vie-103` | M247 | [ ] |
| Austria | Vienna | `at-vie-104` | M247 | [ ] |
| Belgium | Brussels | `be-bru-001` | M247 | [ ] |
| Belgium | Brussels | `be-bru-002` | M247 | [ ] |
| Belgium | Brussels | `be-bru-003` | M247 | [ ] |
| Belgium | Brussels | `be-bru-004` | M247 | [ ] |
| Belgium | Brussels | `be-bru-005` | M247 | [ ] |
| Brazil | Sao Paulo | `br-sao-001` | Qnax | [ ] |
| Brazil | Sao Paulo | `br-sao-002` | Heficed | [ ] |
| Bulgaria | Sofia | `bg-sof-101` | M247 | [ ] |
| Bulgaria | Sofia | `bg-sof-102` | M247 | [ ] |
| Canada | Montreal | `ca-mtr-101` | M247 | [ ] |
| Canada | Montreal | `ca-mtr-102` | M247 | [ ] |
| Canada | Montreal | `ca-mtr-103` | M247 | [ ] |
| Canada | Montreal | `ca-mtr-104` | M247 | [ ] |
| Canada | Montreal | `ca-mtr-105` | M247 | [ ] |
| Canada | Montreal | `ca-mtr-106` | M247 | [ ] |
| Canada | Montreal | `ca-mtr-107` | M247 | [ ] |
| Canada | Montreal | `ca-mtr-108` | M247 | [ ] |
| Canada | Toronto | `ca-tor-101` | Tzulo | [ ] |
| Canada | Toronto | `ca-tor-102` | Tzulo | [ ] |
| Canada | Toronto | `ca-tor-103` | Tzulo | [ ] |
| Canada | Vancouver | `ca-van-002` | 100TB | [ ] |
| Canada | Vancouver | `ca-van-003` | Esecuredata | [ ] |
| Canada | Vancouver | `ca-van-004` | Esecuredata | [ ] |
| Czech Republic | Prague | `cz-prg-001` | M247 | [ ] |
| Czech Republic | Prague | `cz-prg-002` | M247 | [ ] |
| Czech Republic | Prague | `cz-prg-003` | M247 | [ ] |
| Czech Republic | Prague | `cz-prg-004` | M247 | [ ] |
| Czech Republic | Prague | `cz-prg-005` | M247 | [ ] |
| Denmark | Copenhagen | `dk-cph-001` | 31173 | [x] |
| Denmark | Copenhagen | `dk-cph-002` | 31173 | [x] |
| Denmark | Copenhagen | `dk-cph-103` | M247 | [ ] |
| Denmark | Copenhagen | `dk-cph-104` | M247 | [ ] |
| Denmark | Copenhagen | `dk-cph-201` | Blix | [ ] |
| Finland | Helsinki | `fi-hel-001` | Creanova | [x] |
| Finland | Helsinki | `fi-hel-002` | Creanova | [x] |
| Finland | Helsinki | `fi-hel-003` | Creanova | [x] |
| Finland | Helsinki | `fi-hel-004` | Creanova | [x] |
| Finland | Helsinki | `fi-hel-005` | Creanova | [x] |
| Finland | Helsinki | `fi-hel-006` | Creanova | [x] |
| Finland | Helsinki | `fi-hel-007` | Creanova | [x] |
| France | Paris | `fr-par-001` | 31173 | [x] |
| France | Paris | `fr-par-002` | 31173 | [x] |
| France | Paris | `fr-par-003` | 31173 | [x] |
| France | Paris | `fr-par-004` | 31173 | [x] |
| France | Paris | `fr-par-201` | M247 | [ ] |
| France | Paris | `fr-par-202` | M247 | [ ] |
| France | Paris | `fr-par-203` | M247 | [ ] |
| Germany | Frankfurt | `de-fra-001` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-002` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-003` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-004` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-005` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-006` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-007` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-008` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-009` | 31173 | [x] |
| Germany | Frankfurt | `de-fra-201` | M247 | [ ] |
| Germany | Frankfurt | `de-fra-202` | M247 | [ ] |
| Germany | Frankfurt | `de-fra-203` | M247 | [ ] |
| Hong Kong | Hong Kong | `hk-hkg-001` | Leaseweb | [ ] |
| Hong Kong | Hong Kong | `hk-hkg-002` | Leaseweb | [ ] |
| Hong Kong | Hong Kong | `hk-hkg-003` | Leaseweb | [ ] |
| Hong Kong | Hong Kong | `hk-hkg-101` | M247 | [ ] |
| Hong Kong | Hong Kong | `hk-hkg-102` | M247 | [ ] |
| Hungary | Budapest | `hu-bud-003` | M247 | [ ] |
| Hungary | Budapest | `hu-bud-004` | M247 | [ ] |
| Ireland | Dublin | `ie-dub-001` | M247 | [ ] |
| Ireland | Dublin | `ie-dub-002` | M247 | [ ] |
| Israel | Tel Aviv | `il-tlv-001` | HQServ | [ ] |
| Italy | Milan | `it-mil-101` | M247 | [ ] |
| Italy | Milan | `it-mil-102` | M247 | [ ] |
| Italy | Milan | `it-mil-103` | M247 | [ ] |
| Japan | Tokyo | `jp-tyo-101` | M247 | [ ] |
| Japan | Tokyo | `jp-tyo-102` | M247 | [ ] |
| Japan | Tokyo | `jp-tyo-103` | M247 | [ ] |
| Japan | Tokyo | `jp-tyo-104` | M247 | [ ] |
| Japan | Tokyo | `jp-tyo-105` | M247 | [ ] |
| Latvia | Riga | `lv-rix-001` | Makonix | [ ] |
| Luxembourg | Luxembourg | `lu-lux-001` | Evoluso | [ ] |
| Luxembourg | Luxembourg | `lu-lux-002` | Evoluso | [ ] |
| Moldova | Chisinau | `md-kiv-001` | Trabia | [ ] |
| Netherlands | Amsterdam | `nl-ams-001` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-002` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-003` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-004` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-005` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-006` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-009` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-010` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-011` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-012` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-013` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-014` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-015` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-016` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-017` | 31173 | [x] |
| Netherlands | Amsterdam | `nl-ams-018` | 31173 | [x] |
| New Zealand | Auckland | `nz-akl-001` | Intergrid | [ ] |
| Norway | Oslo | `no-osl-001` | Blix | [x] |
| Norway | Oslo | `no-osl-002` | Blix | [x] |
| Norway | Oslo | `no-osl-003` | Blix | [x] |
| Norway | Oslo | `no-osl-004` | Blix | [x] |
| Poland | Warsaw | `pl-waw-001` | M247 | [ ] |
| Poland | Warsaw | `pl-waw-002` | M247 | [ ] |
| Poland | Warsaw | `pl-waw-003` | M247 | [ ] |
| Poland | Warsaw | `pl-waw-004` | M247 | [ ] |
| Poland | Warsaw | `pl-waw-005` | M247 | [ ] |
| Poland | Warsaw | `pl-waw-006` | M247 | [ ] |
| Romania | Bucharest | `ro-buh-101` | M247 | [ ] |
| Romania | Bucharest | `ro-buh-102` | M247 | [ ] |
| Romania | Bucharest | `ro-buh-103` | M247 | [ ] |
| Romania | Bucharest | `ro-buh-104` | M247 | [ ] |
| Serbia | Belgrade | `rs-beg-002` | M247 | [ ] |
| Serbia | Belgrade | `rs-beg-003` | M247 | [ ] |
| Serbia | Nis | `rs-ini-001` | ninet | [ ] |
| Singapore | Singapore | `sg-sin-201` | M247 | [ ] |
| Singapore | Singapore | `sg-sin-202` | M247 | [ ] |
| Spain | Madrid | `es-mad-001` | M247 | [ ] |
| Spain | Madrid | `es-mad-002` | M247 | [ ] |
| Spain | Madrid | `es-mad-003` | M247 | [ ] |
| Spain | Madrid | `es-mad-004` | M247 | [ ] |
| Spain | Madrid | `es-mad-005` | M247 | [ ] |
| Sweden | Gothenburg | `se-got-005` | 31173 | [x] |
| Sweden | Gothenburg | `se-got-006` | 31173 | [x] |
| Sweden | Gothenburg | `se-got-007` | 31173 | [x] |
| Sweden | Gothenburg | `se-got-008` | 31173 | [x] |
| Sweden | Gothenburg | `se-got-009` | 31173 | [x] |
| Sweden | Gothenburg | `se-got-010` | 31173 | [x] |
| Sweden | Gothenburg | `se-got-011` | 31173 | [x] |
| Sweden | Gothenburg | `se-got-012` | 31173 | [x] |
| Sweden | Helsingborg | `se-hel-001` | 31173 | [x] |
| Sweden | Helsingborg | `se-hel-002` | 31173 | [x] |
| Sweden | Malmö | `se-mma-001` | 31173 | [x] |
| Sweden | Malmö | `se-mma-002` | 31173 | [x] |
| Sweden | Malmö | `se-mma-003` | 31173 | [x] |
| Sweden | Malmö | `se-mma-004` | 31173 | [x] |
| Sweden | Malmö | `se-mma-005` | 31173 | [x] |
| Sweden | Malmö | `se-mma-006` | 31173 | [x] |
| Sweden | Malmö | `se-mma-007` | 31173 | [x] |
| Sweden | Malmö | `se-mma-013` | 31173 | [x] |
| Sweden | Malmö | `se-mma-014` | 31173 | [x] |
| Sweden | Malmö | `se-mma-015` | 31173 | [x] |
| Sweden | Malmö | `se-mma-016` | 31173 | [x] |
| Sweden | Malmö | `se-mma-017` | 31173 | [x] |
| Sweden | Malmö | `se-mma-018` | 31173 | [x] |
| Sweden | Malmö | `se-mma-019` | 31173 | [x] |
| Sweden | Malmö | `se-mma-020` | 31173 | [x] |
| Sweden | Malmö | `se-mma-021` | 31173 | [x] |
| Sweden | Malmö | `se-mma-022` | 31173 | [x] |
| Sweden | Malmö | `se-mma-023` | 31173 | [x] |
| Sweden | Malmö | `se-mma-107` | 31173 | [x] |
| Sweden | Malmö | `se-mma-108` | 31173 | [x] |
| Sweden | Malmö | `se-mma-109` | 31173 | [x] |
| Sweden | Malmö | `se-mma-110` | 31173 | [x] |
| Sweden | Malmö | `se-mma-111` | 31173 | [x] |
| Sweden | Malmö | `se-mma-112` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-006` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-007` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-008` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-009` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-010` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-011` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-012` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-013` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-014` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-015` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-016` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-017` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-018` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-019` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-020` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-021` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-022` | 31173 | [x] |
| Sweden | Stockholm | `se-sto-023` | 31173 | [x] |
| Switzerland | Zurich | `ch-zrh-001` | 31173 | [x] |
| Switzerland | Zurich | `ch-zrh-002` | 31173 | [x] |
| Switzerland | Zurich | `ch-zrh-003` | 31173 | [x] |
| Switzerland | Zurich | `ch-zrh-004` | 31173 | [x] |
| Switzerland | Zurich | `ch-zrh-201` | PrivateLayer | [ ] |
| Switzerland | Zurich | `ch-zrh-202` | PrivateLayer | [ ] |
| Switzerland | Zurich | `ch-zrh-301` | M247 | [ ] |
| Switzerland | Zurich | `ch-zrh-302` | M247 | [ ] |
| Switzerland | Zurich | `ch-zrh-303` | M247 | [ ] |
| Switzerland | Zurich | `ch-zrh-304` | M247 | [ ] |
| UK | London | `gb-lon-001` | 31173 | [x] |
| UK | London | `gb-lon-002` | 31173 | [x] |
| UK | London | `gb-lon-003` | 31173 | [x] |
| UK | London | `gb-lon-004` | 31173 | [x] |
| UK | London | `gb-lon-005` | 31173 | [x] |
| UK | London | `gb-lon-006` | 31173 | [x] |
| UK | London | `gb-lon-008` | 31173 | [x] |
| UK | London | `gb-lon-009` | 31173 | [x] |
| UK | London | `gb-lon-101` | M247 | [ ] |
| UK | London | `gb-lon-102` | M247 | [ ] |
| UK | Manchester | `gb-mnc-101` | M247 | [ ] |
| UK | Manchester | `gb-mnc-102` | M247 | [ ] |
| UK | Manchester | `gb-mnc-103` | M247 | [ ] |
| UK | Manchester | `gb-mnc-106` | M247 | [ ] |
| USA | Atlanta GA | `us-atl-002` | Quadranet | [ ] |
| USA | Atlanta GA | `us-atl-003` | 100TB | [ ] |
| USA | Atlanta GA | `us-atl-101` | 100TB | [ ] |
| USA | Atlanta GA | `us-atl-102` | 100TB | [ ] |
| USA | Atlanta GA | `us-atl-103` | 100TB | [ ] |
| USA | Atlanta GA | `us-atl-104` | 100TB | [ ] |
| USA | Atlanta GA | `us-atl-105` | 100TB | [ ] |
| USA | Chicago IL | `us-chi-001` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-002` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-003` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-004` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-005` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-006` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-007` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-008` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-009` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-010` | Tzulo | [ ] |
| USA | Chicago IL | `us-chi-101` | Quadranet | [ ] |
| USA | Dallas TX | `us-dal-001` | Quadranet | [ ] |
| USA | Dallas TX | `us-dal-002` | Quadranet | [ ] |
| USA | Dallas TX | `us-dal-101` | 100TB | [ ] |
| USA | Dallas TX | `us-dal-102` | 100TB | [ ] |
| USA | Dallas TX | `us-dal-103` | 100TB | [ ] |
| USA | Dallas TX | `us-dal-104` | 100TB | [ ] |
| USA | Dallas TX | `us-dal-105` | 100TB | [ ] |
| USA | Dallas TX | `us-dal-201` | M247 | [ ] |
| USA | Dallas TX | `us-dal-202` | M247 | [ ] |
| USA | Dallas TX | `us-dal-203` | M247 | [ ] |
| USA | Dallas TX | `us-dal-204` | M247 | [ ] |
| USA | Denver CO | `us-den-001` | Tzulo | [ ] |
| USA | Denver CO | `us-den-002` | Tzulo | [ ] |
| USA | Denver CO | `us-den-003` | Tzulo | [ ] |
| USA | Los Angeles CA | `us-lax-001` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-002` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-003` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-004` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-005` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-006` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-007` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-008` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-009` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-010` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-011` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-012` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-013` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-014` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-015` | M247 | [ ] |
| USA | Los Angeles CA | `us-lax-101` | Tzulo | [ ] |
| USA | Los Angeles CA | `us-lax-102` | Tzulo | [ ] |
| USA | Los Angeles CA | `us-lax-201` | 100TB | [ ] |
| USA | Los Angeles CA | `us-lax-202` | 100TB | [ ] |
| USA | Miami FL | `us-mia-201` | M247 | [ ] |
| USA | Miami FL | `us-mia-202` | M247 | [ ] |
| USA | Miami FL | `us-mia-203` | M247 | [ ] |
| USA | Miami FL | `us-mia-204` | M247 | [ ] |
| USA | Miami FL | `us-mia-205` | M247 | [ ] |
| USA | Miami FL | `us-mia-206` | M247 | [ ] |
| USA | New York NY | `us-nyc-101` | 100TB | [ ] |
| USA | New York NY | `us-nyc-102` | 100TB | [ ] |
| USA | New York NY | `us-nyc-201` | M247 | [ ] |
| USA | New York NY | `us-nyc-202` | M247 | [ ] |
| USA | New York NY | `us-nyc-203` | M247 | [ ] |
| USA | New York NY | `us-nyc-204` | M247 | [ ] |
| USA | New York NY | `us-nyc-205` | M247 | [ ] |
| USA | New York NY | `us-nyc-206` | M247 | [ ] |
| USA | New York NY | `us-nyc-207` | M247 | [ ] |
| USA | New York NY | `us-nyc-208` | M247 | [ ] |
| USA | New York NY | `us-nyc-209` | M247 | [ ] |
| USA | New York NY | `us-nyc-211` | M247 | [ ] |
| USA | New York NY | `us-nyc-212` | M247 | [ ] |
| USA | New York NY | `us-nyc-213` | M247 | [ ] |
| USA | New York NY | `us-nyc-214` | M247 | [ ] |
| USA | New York NY | `us-nyc-215` | M247 | [ ] |
| USA | New York NY | `us-nyc-216` | M247 | [ ] |
| USA | New York NY | `us-nyc-217` | M247 | [ ] |
| USA | New York NY | `us-nyc-218` | M247 | [ ] |
| USA | Phoenix AZ | `us-phx-004` | 100TB | [ ] |
| USA | Phoenix AZ | `us-phx-101` | Tzulo | [ ] |
| USA | Phoenix AZ | `us-phx-102` | Tzulo | [ ] |
| USA | Phoenix AZ | `us-phx-103` | Tzulo | [ ] |
| USA | Raleigh NC | `us-rag-101` | Tzulo | [ ] |
| USA | Raleigh NC | `us-rag-102` | Tzulo | [ ] |
| USA | Raleigh NC | `us-rag-103` | Tzulo | [ ] |
| USA | Salt Lake City UT | `us-slc-101` | 100TB | [ ] |
| USA | Salt Lake City UT | `us-slc-102` | 100TB | [ ] |
| USA | Salt Lake City UT | `us-slc-103` | 100TB | [ ] |
| USA | Salt Lake City UT | `us-slc-104` | 100TB | [ ] |
| USA | Salt Lake City UT | `us-slc-105` | 100TB | [ ] |
| USA | Salt Lake City UT | `us-slc-106` | 100TB | [ ] |
| USA | San Jose CA | `us-sjc-001` | Tzulo | [ ] |
| USA | San Jose CA | `us-sjc-002` | Tzulo | [ ] |
| USA | San Jose CA | `us-sjc-003` | Tzulo | [ ] |
| USA | Seattle WA | `us-sea-002` | 100TB | [ ] |
| USA | Seattle WA | `us-sea-003` | 100TB | [ ] |
| USA | Seattle WA | `us-sea-004` | 100TB | [ ] |
| USA | Seattle WA | `us-sea-101` | Tzulo | [ ] |
| USA | Seattle WA | `us-sea-102` | Tzulo | [ ] |
| USA | Seattle WA | `us-sea-103` | Tzulo | [ ] |
| USA | Secaucus NJ | `us-uyk-001` | Quadranet | [ ] |
| USA | Secaucus NJ | `us-uyk-002` | Quadranet | [ ] |
| United Arab Emirates | Dubai | `ae-dxb-001` | M247 | [ ] |