## TLDR

💁 To use with Wireguard, see [Wireguard#Custom-setup](Wireguard#Custom-setup).
Wireguard usually is more stable and more performant than OpenVPN.

For OpenVPN:

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=torguard \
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
      - VPN_SERVICE_PROVIDER=torguard
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=torguard`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | City | Hostname | TCP | UDP |
| --- | --- | --- | --- | --- |
| Australia | Sydney | `au.torguardvpnaccess.com` | ✅ | ✅ |
| Austria |  | `aus.torguardvpnaccess.com` | ✅ | ✅ |
| Belarus |  | `bl.torguardvpnaccess.com` | ✅ | ✅ |
| Belgium |  | `bg.torguardvpnaccess.com` | ✅ | ✅ |
| Brazil |  | `br.torguardvpnaccess.com` | ✅ | ✅ |
| Bulgaria |  | `bul.torguardvpnaccess.com` | ✅ | ✅ |
| Canada | Toronto | `ca.torguardvpnaccess.com` | ✅ | ✅ |
| Canada | Vancouver | `vanc.ca.west.torguardvpnaccess.com` | ✅ | ✅ |
| Chile |  | `chil.torguardvpnaccess.com` | ✅ | ✅ |
| Cyprus |  | `cp.torguardvpnaccess.com` | ✅ | ✅ |
| Czech |  | `czech.torguardvpnaccess.com` | ✅ | ✅ |
| Denmark |  | `den.torguardvpnaccess.com` | ✅ | ✅ |
| Finland |  | `fin.torguardvpnaccess.com` | ✅ | ✅ |
| France |  | `fr.torguardvpnaccess.com` | ✅ | ✅ |
| Germany |  | `gr.torguardvpnaccess.com` | ✅ | ✅ |
| Greece |  | `gre.torguardvpnaccess.com` | ✅ | ✅ |
| Hong | Kong | `hk.torguardvpnaccess.com` | ✅ | ✅ |
| Hungary |  | `hg.torguardvpnaccess.com` | ✅ | ✅ |
| Iceland |  | `ice.torguardvpnaccess.com` | ✅ | ✅ |
| India | Bangalore | `in.torguardvpnaccess.com` | ✅ | ✅ |
| Ireland |  | `ire.torguardvpnaccess.com` | ✅ | ✅ |
| Israel |  | `isr.torguardvpnaccess.com` | ✅ | ✅ |
| Italy |  | `it.torguardvpnaccess.com` | ✅ | ✅ |
| Japan |  | `jp.torguardvpnaccess.com` | ✅ | ✅ |
| Latvia |  | `lv.torguardvpnaccess.com` | ✅ | ✅ |
| Luxembourg |  | `lux.torguardvpnaccess.com` | ✅ | ✅ |
| Mexico |  | `mx.torguardvpnaccess.com` | ✅ | ✅ |
| Moldova |  | `md.torguardvpnaccess.com` | ✅ | ✅ |
| Netherlands |  | `nl.torguardvpnaccess.com` | ✅ | ✅ |
| New | Zealand | `nz.torguardvpnaccess.com` | ✅ | ✅ |
| Norway |  | `no.torguardvpnaccess.com` | ✅ | ✅ |
| Poland |  | `pl.torguardvpnaccess.com` | ✅ | ✅ |
| Portugal |  | `por.torguardvpnaccess.com` | ✅ | ✅ |
| Romania |  | `ro.torguardvpnaccess.com` | ✅ | ✅ |
| Singapore |  | `singp.torguardvpnaccess.com` | ✅ | ✅ |
| Slovakia |  | `slk.torguardvpnaccess.com` | ✅ | ✅ |
| South | Korea | `sk.torguardvpnaccess.com` | ✅ | ✅ |
| Spain |  | `sp.torguardvpnaccess.com` | ✅ | ✅ |
| Sweden |  | `swe.torguardvpnaccess.com` | ✅ | ✅ |
| Switzerland |  | `swiss.torguardvpnaccess.com` | ✅ | ✅ |
| Taiwan |  | `tw.torguardvpnaccess.com` | ✅ | ✅ |
| Thailand |  | `thai.torguardvpnaccess.com` | ✅ | ✅ |
| UAE |  | `uae.secureconnect.me` | ✅ | ✅ |
| UK | London | `uk.torguardvpnaccess.com` | ✅ | ✅ |
| USA | Atlanta | `atl.east.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | Chicago | `chi.central.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | Dallas | `dal.central.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | Las Vegas | `lv.west.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | Los Angeles | `la.west.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | Miami | `fl.east.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | New Jersey | `nj.east.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | New York | `ny.east.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | San Francisco | `sf.west.usa.torguardvpnaccess.com` | ✅ | ✅ |
| USA | Seattle | `sa.west.usa.torguardvpnaccess.com` | ✅ | ✅ |
