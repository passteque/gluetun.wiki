## TLDR

💁 To use with Wireguard, see [Wireguard#Custom-setup](Wireguard#Custom-setup).

For OpenVPN:

1. Follow the steps here: [Client key](Client-key)
1. Follow the steps here: [Client certificate](Client-certificate)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP="vpn unlimited" \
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
      - VPNSP=vpn unlimited
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - COUNTRY=Netherlands
```

## Required environment variables

- `VPNSP=vpn unlimited`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `COUNTRY`: Comma separated list of [countries](#Servers)
- `REGION`: Comma separated list of [regions](#Servers)
- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | City | Hostname |
| --- | --- | --- |
| Australia | Sydney | au.vpn unlimitedvpnaccess.com |
| Austria | | aus.vpn unlimitedvpnaccess.com |
| Belarus | | bl.vpn unlimitedvpnaccess.com |
| Belgium | | bg.vpn unlimitedvpnaccess.com |
| Brazil | | br.vpn unlimitedvpnaccess.com |
| Bulgaria | | bul.vpn unlimitedvpnaccess.com |
| Canada | Toronto | ca.vpn unlimitedvpnaccess.com |
| Canada | Vancouver | vanc.ca.west.vpn unlimitedvpnaccess.com |
| Chile | | chil.vpn unlimitedvpnaccess.com |
| Cyprus | | cp.vpn unlimitedvpnaccess.com |
| Czech | | czech.vpn unlimitedvpnaccess.com |
| Denmark | | den.vpn unlimitedvpnaccess.com |
| Finland | | fin.vpn unlimitedvpnaccess.com |
| France | | fr.vpn unlimitedvpnaccess.com |
| Germany | | gr.vpn unlimitedvpnaccess.com |
| Greece | | gre.vpn unlimitedvpnaccess.com |
| Hong | Kong | hk.vpn unlimitedvpnaccess.com |
| Hungary | | hg.vpn unlimitedvpnaccess.com |
| Iceland | | ice.vpn unlimitedvpnaccess.com |
| India | Bangalore | in.vpn unlimitedvpnaccess.com |
| Ireland | | ire.vpn unlimitedvpnaccess.com |
| Israel | | isr.vpn unlimitedvpnaccess.com |
| Italy | | it.vpn unlimitedvpnaccess.com |
| Japan | | jp.vpn unlimitedvpnaccess.com |
| Latvia | | lv.vpn unlimitedvpnaccess.com |
| Luxembourg | | lux.vpn unlimitedvpnaccess.com |
| Mexico | | mx.vpn unlimitedvpnaccess.com |
| Moldova | | md.vpn unlimitedvpnaccess.com |
| Netherlands | | nl.vpn unlimitedvpnaccess.com |
| New | Zealand | nz.vpn unlimitedvpnaccess.com |
| Norway | | no.vpn unlimitedvpnaccess.com |
| Poland | | pl.vpn unlimitedvpnaccess.com |
| Portugal | | por.vpn unlimitedvpnaccess.com |
| Romania | | ro.vpn unlimitedvpnaccess.com |
| Singapore | | singp.vpn unlimitedvpnaccess.com |
| Slovakia | | slk.vpn unlimitedvpnaccess.com |
| South | Korea | sk.vpn unlimitedvpnaccess.com |
| Spain | | sp.vpn unlimitedvpnaccess.com |
| Sweden | | swe.vpn unlimitedvpnaccess.com |
| Switzerland | | swiss.vpn unlimitedvpnaccess.com |
| Taiwan | | tw.vpn unlimitedvpnaccess.com |
| Thailand | | thai.vpn unlimitedvpnaccess.com |
| UAE | | uae.secureconnect.me |
| UK | London | uk.vpn unlimitedvpnaccess.com |
| USA | Atlanta | atl.east.usa.vpn unlimitedvpnaccess.com |
| USA | Chicago | chi.central.usa.vpn unlimitedvpnaccess.com |
| USA | Dallas | dal.central.usa.vpn unlimitedvpnaccess.com |
| USA | Las Vegas | lv.west.usa.vpn unlimitedvpnaccess.com |
| USA | Los Angeles | la.west.usa.vpn unlimitedvpnaccess.com |
| USA | Miami | fl.east.usa.vpn unlimitedvpnaccess.com |
| USA | New Jersey | nj.east.usa.vpn unlimitedvpnaccess.com |
| USA | New York | ny.east.usa.vpn unlimitedvpnaccess.com |
| USA | San Francisco | sf.west.usa.vpn unlimitedvpnaccess.com |
| USA | Seattle | sa.west.usa.vpn unlimitedvpnaccess.com |
