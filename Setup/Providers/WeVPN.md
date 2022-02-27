## TLDR

💁 To use with Wireguard, see [Wireguard#Custom-setup](Wireguard#Custom-setup).

1. Follow the steps here: [Client key](OpenVPN-client-key)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=wevpn \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e SERVER_CITIES=Amsterdam qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=wevpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_CITIES=Amsterdam
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=wevpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)
- `VPN_ENDPOINT_PORT`: Custom OpenVPN server endpoint port
  - For TCP: `53`, `1195`, `1199` or `2018`
  - For UDP: `80`, `1194` or `1198`

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| City | Hostname | TCP | UDP |
| --- | --- | --- | --- |
| Amsterdam | `amsterdam.wevpn.com` | ❌ | ✅ |
| Athens | `athens.wevpn.com` | ❌ | ✅ |
| Atlanta | `atlanta.wevpn.com` | ❌ | ✅ |
| Auckland | `auckland.wevpn.com` | ❌ | ✅ |
| Belgrade | `belgrade.wevpn.com` | ❌ | ✅ |
| Brussels | `brussels.wevpn.com` | ❌ | ✅ |
| Bucharest | `bucharest.wevpn.com` | ❌ | ✅ |
| Budapest | `budapest.wevpn.com` | ❌ | ✅ |
| Buenos Aires | `buenosaires.wevpn.com` | ❌ | ✅ |
| Cairo | `cairo.wevpn.com` | ❌ | ✅ |
| Chennai | `chennai.wevpn.com` | ❌ | ✅ |
| Chicago | `chicago.wevpn.com` | ❌ | ✅ |
| Copenhagen | `copenhagen.wevpn.com` | ❌ | ✅ |
| Dallas | `dallas.wevpn.com` | ❌ | ✅ |
| Denizli | `bursa.wevpn.com` | ❌ | ✅ |
| Denver | `denver.wevpn.com` | ❌ | ✅ |
| Dubai | `dubai.wevpn.com` | ❌ | ✅ |
| Dublin | `dublin.wevpn.com` | ❌ | ✅ |
| Frankfurt | `frankfurt.wevpn.com` | ❌ | ✅ |
| Hanoi | `hanoi.wevpn.com` | ❌ | ✅ |
| Helsinki | `helsinki.wevpn.com` | ❌ | ✅ |
| Hong Kong | `hongkong.wevpn.com` | ❌ | ✅ |
| Jakarta | `jakarta.wevpn.com` | ❌ | ✅ |
| Johannesburg | `johannesburg.wevpn.com` | ❌ | ✅ |
| Kiev | `kyiv.wevpn.com` | ❌ | ✅ |
| Lagos | `lagos.wevpn.com` | ❌ | ✅ |
| Lisbon | `lisbon.wevpn.com` | ❌ | ✅ |
| London | `london.wevpn.com` | ❌ | ✅ |
| London-PF | `london-pf.wevpn.com` | ❌ | ✅ |
| Los Angeles | `losangeles.wevpn.com` | ❌ | ✅ |
| Los Angeles-PF | `losangeles-pf.wevpn.com` | ❌ | ✅ |
| Luxembourg | `luxembourg.wevpn.com` | ❌ | ✅ |
| Madrid | `madrid.wevpn.com` | ❌ | ✅ |
| Manchester | `manchester.wevpn.com` | ❌ | ✅ |
| Manila | `manila.wevpn.com` | ❌ | ✅ |
| Melbourne | `melbourne.wevpn.com` | ❌ | ✅ |
| Mexico City | `mexico.wevpn.com` | ❌ | ✅ |
| Miami | `miami.wevpn.com` | ❌ | ✅ |
| Milan | `milan.wevpn.com` | ❌ | ✅ |
| Montreal | `montreal.wevpn.com` | ❌ | ✅ |
| Moscow | `moscow.wevpn.com` | ❌ | ✅ |
| New Jersey | `newjersey.wevpn.com` | ❌ | ✅ |
| New York | `newyork.wevpn.com` | ❌ | ✅ |
| New York-PF | `newyork-pf.wevpn.com` | ❌ | ✅ |
| Oslo | `oslo.wevpn.com` | ❌ | ✅ |
| Oulu | `oulu.wevpn.com` | ❌ | ✅ |
| Paris | `paris.wevpn.com` | ❌ | ✅ |
| Phoenix | `phoenix.wevpn.com` | ❌ | ✅ |
| Prague | `prague.wevpn.com` | ❌ | ✅ |
| Salt Lake City | `saltlakecity.wevpn.com` | ❌ | ✅ |
| San Jose | `sanjose.wevpn.com` | ❌ | ✅ |
| Sao Paulo | `saopaulo.wevpn.com` | ❌ | ✅ |
| Seattle | `seattle.wevpn.com` | ❌ | ✅ |
| Seoul | `seoul.wevpn.com` | ❌ | ✅ |
| Sibu | `kualalumpur.wevpn.com` | ❌ | ✅ |
| Singapore | `singapore.wevpn.com` | ❌ | ✅ |
| Sofia | `sofia.wevpn.com` | ❌ | ✅ |
| St Petersburg | `petersburg.wevpn.com` | ❌ | ✅ |
| Stockholm | `stockholm.wevpn.com` | ❌ | ✅ |
| Sydney | `sydney.wevpn.com` | ❌ | ✅ |
| Taipei | `taipei.wevpn.com` | ❌ | ✅ |
| Tel Aviv | `telaviv.wevpn.com` | ❌ | ✅ |
| Tokyo | `tokyo.wevpn.com` | ❌ | ✅ |
| Toronto | `toronto.wevpn.com` | ❌ | ✅ |
| Vancouver | `vancouver.wevpn.com` | ❌ | ✅ |
| Vienna | `vienna.wevpn.com` | ❌ | ✅ |
| Warsaw | `warsaw.wevpn.com` | ❌ | ✅ |
| Washington DC | `washington.wevpn.com` | ❌ | ✅ |
| Zurich | `zurich.wevpn.com` | ❌ | ✅ |
