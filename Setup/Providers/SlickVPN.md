## TLDR

1. Follow the steps here: [OpenVPN client certificate](OpenVPN-client-certificate)
1. Follow the steps here: [OpenVPN encrypted key](OpenVPN-encrypted-key)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=slickvpn \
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
      - VPN_SERVICE_PROVIDER=slickvpn
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=slickvpn`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_REGIONS`: Comma separated list of [regions](#Servers)
- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Region | Country | City | Hostname |
| --- | --- | --- | --- |
| Oceania | Australia | Brisbane | `gw1.bne1.slickvpn.com` |
| Oceania | Australia | Melbourne | `gw2.mel1.slickvpn.com` |
| Oceania | Australia | Perth | `gw3.per1.slickvpn.com` |
| Oceania | Australia | Sydney | `gw1.syd1.slickvpn.com` |
| Oceania | Australia | Sydney | `gw1.syd2.slickvpn.com` |
| Oceania | Australia | Sydney | `gw2.syd2.slickvpn.com` |
| Europe | Austria | Graz | `gw1.grz1.slickvpn.com` |
| Europe | Belgium | Ostend | `gw1.ost2.slickvpn.com` |
| Europe | Belgium | Ostend | `gw2.ost2.slickvpn.com` |
| South America | Brazil | Sao Paulo | `gw1.gru2.slickvpn.com` |
| North America | Canada | Montreal | `gw1.yul1.slickvpn.com` |
| North America | Canada | Montreal | `gw1.yul2.slickvpn.com` |
| North America | Canada | Montreal | `gw2.yul2.slickvpn.com` |
| North America | Canada | Toronto | `gw1.yyz1.slickvpn.com` |
| North America | Canada | Toronto | `gw2.yyz1.slickvpn.com` |
| North America | Canada | Vancouver | `gw1.yvr1.slickvpn.com` |
| South America | Chile | Vina del Mar | `gw1.kna1.slickvpn.com` |
| Europe | Czech Republic | Prague | `gw1.prg1.slickvpn.com` |
| Europe | Czech Republic | Prague | `gw1.prg2.slickvpn.com` |
| Europe | Czech Republic | Prague | `gw2.prg1.slickvpn.com` |
| Europe | Denmark | Copenhagen | `gw1.cph1.slickvpn.com` |
| Europe | Estonia | Tallinn | `gw1.tll1.slickvpn.com` |
| Europe | France | Lille | `gw1.lil1.slickvpn.com` |
| Europe | France | Paris | `gw1.cdg1.slickvpn.com` |
| Europe | Germany | Frankfurt | `gw1.fra1.slickvpn.com` |
| Europe | Germany | Frankfurt | `gw1.fra2.slickvpn.com` |
| Europe | Germany | Frankfurt | `gw2.fra1.slickvpn.com` |
| Europe | Germany | Nürnberg | `gw1.nue1.slickvpn.com` |
| Europe | Greece | Athens | `gw1.ath1.slickvpn.com` |
| Europe | Greece | Thessaloniki | `gw1.skg1.slickvpn.com` |
| Asia | Hong Kong | Hong Kong | `gw1.hkg2.slickvpn.com` |
| Europe | Hungary | Budapest | `gw1.bud1.slickvpn.com` |
| Europe | Iceland | Reykjavik | `gw1.rkv1.slickvpn.com` |
| Asia | India | Bangalore | `gw1.blr1.slickvpn.com` |
| Asia | India | Mumbai | `gw1.bom1.slickvpn.com` |
| Asia | Indonesia | Jakarta | `gw1.cgk1.slickvpn.com` |
| Europe | Ireland | Dublin | `gw1.dub1.slickvpn.com` |
| Asia | Israel | Tel Aviv Yafo | `gw1.tlv2.slickvpn.com` |
| Europe | Italy | Milan | `gw1.mxp1.slickvpn.com` |
| Europe | Italy | Milan | `gw1.mxp2.slickvpn.com` |
| Europe | Italy | Milan | `gw2.mxp2.slickvpn.com` |
| Asia | Japan | Tokyo | `gw1.nrt1.slickvpn.com` |
| Asia | Malaysia | Kuala Lumpur | `gw1.kul1.slickvpn.com` |
| Europe | Moldova | Chisinau | `gw1.kiv1.slickvpn.com` |
| Europe | Netherlands | Amsterdam | `gw1.ams1.slickvpn.com` |
| Europe | Netherlands | Amsterdam | `gw1.ams2.slickvpn.com` |
| Europe | Netherlands | Amsterdam | `gw1.ams3.slickvpn.com` |
| Europe | Netherlands | Amsterdam | `gw1.ams4.slickvpn.com` |
| Europe | Netherlands | Amsterdam | `gw2.ams3.slickvpn.com` |
| Europe | Norway | Torp | `gw1.trf1.slickvpn.com` |
| North America | Panama | Panama City | `gw2.pty1.slickvpn.com` |
| Europe | Poland | Warsaw | `gw1.waw1.slickvpn.com` |
| Europe | Romania | Bucharest | `gw1.buh2.slickvpn.com` |
| Europe | Russian Federation | Moscow | `gw1.svo1.slickvpn.com` |
| Europe | Russian Federation | Moscow | `gw1.svo2.slickvpn.com` |
| Europe | Russian Federation | St Petersburg | `gw1.led1.slickvpn.com` |
| Europe | Serbia | Belgrade | `gw1.beg1.slickvpn.com` |
| Asia | Singapore | Singapore | `gw1.sin1.slickvpn.com` |
| Asia | Singapore | Singapore | `gw1.sin2.slickvpn.com` |
| Asia | Singapore | Singapore | `gw2.sin2.slickvpn.com` |
| Europe | Slovenia | Ljubljana | `gw1.lju1.slickvpn.com` |
| Europe | Spain | Barcelona | `gw2.bcn2.slickvpn.com` |
| Europe | Spain | Madrid | `gw1.mad1.slickvpn.com` |
| Europe | Sweden | Halmstad | `gw1.had2.slickvpn.com` |
| Europe | Sweden | Stockholm | `gw1.arn1.slickvpn.com` |
| Europe | Sweden | Stockholm | `gw1.arn3.slickvpn.com` |
| Europe | Switzerland | Zurich | `gw1.zrh1.slickvpn.com` |
| Asia | Taiwan | Taipei | `gw2.tpe1.slickvpn.com` |
| Asia | Thailand | Bangkok | `gw1.bkk1.slickvpn.com` |
| Asia | Turkey | Bursa | `gw1.yei1.slickvpn.com` |
| Europe | Ukraine | Kiev | `gw1.iev1.slickvpn.com` |
| Europe | United Kingdom | Coventry | `gw1.cvt1.slickvpn.com` |
| Europe | United Kingdom | Eastleigh near Southampton | `gw1.sou1.slickvpn.com` |
| Europe | United Kingdom | Eastleigh near Southampton | `gw3.sou1.slickvpn.com` |
| Europe | United Kingdom | Isle Of Man | `gw1.iom1.slickvpn.com` |
| Europe | United Kingdom | London | `gw1.lhr1.slickvpn.com` |
| Europe | United Kingdom | London | `gw1.lhr2.slickvpn.com` |
| Europe | United Kingdom | London | `gw2.lhr2.slickvpn.com` |
| Europe | United Kingdom | London | `gw3.lhr1.slickvpn.com` |
| Europe | United Kingdom | London | `gw3.lhr2.slickvpn.com` |
| Europe | United Kingdom | London | `gw4.lhr1.slickvpn.com` |
| Europe | United Kingdom | Manchester | `gw1.man2.slickvpn.com` |
| Europe | United Kingdom | Rochester | `gw1.rcs1.slickvpn.com` |
| North America | United States | Atlanta | `gw1.atl1.slickvpn.com` |
| North America | United States | Atlanta | `gw1.atl3.slickvpn.com` |
| North America | United States | Atlanta | `gw2.atl3.slickvpn.com` |
| North America | United States | Boston | `gw1.bos1.slickvpn.com` |
| North America | United States | Buffalo | `gw1.buf1.slickvpn.com` |
| North America | United States | Charlotte | `gw2.clt1.slickvpn.com` |
| North America | United States | Chicago | `gw1.ord3.slickvpn.com` |
| North America | United States | Chicago | `gw1.ord4.slickvpn.com` |
| North America | United States | Chicago | `gw2.ord1.slickvpn.com` |
| North America | United States | Columbus | `gw1.cmh1.slickvpn.com` |
| North America | United States | Dallas | `gw1.dfw2.slickvpn.com` |
| North America | United States | Dallas | `gw1.dfw3.slickvpn.com` |
| North America | United States | Dallas | `gw2.dfw3.slickvpn.com` |
| North America | United States | Dallas | `gw3.dfw3.slickvpn.com` |
| North America | United States | Denver | `gw1.den1.slickvpn.com` |
| North America | United States | Dubuque | `gw1.dbq1.slickvpn.com` |
| North America | United States | Houston | `gw2.hou1.slickvpn.com` |
| North America | United States | Kansas City | `gw1.mci2.slickvpn.com` |
| North America | United States | Las Vegas | `gw1.las1.slickvpn.com` |
| North America | United States | Los Angeles | `gw1.lax1.slickvpn.com` |
| North America | United States | Los Angeles | `gw1.lax2.slickvpn.com` |
| North America | United States | Los Angeles | `gw3.lax3.slickvpn.com` |
| North America | United States | Miami | `gw2.mia3.slickvpn.com` |
| North America | United States | Miami | `gw2.mia4.slickvpn.com` |
| North America | United States | Morganton | `gw1.mrn1.slickvpn.com` |
| North America | United States | New York | `gw1.lga1.slickvpn.com` |
| North America | United States | New York | `gw1.lga2.slickvpn.com` |
| North America | United States | Newark | `gw1.ewr1.slickvpn.com` |
| North America | United States | Newark | `gw2.ewr1.slickvpn.com` |
| North America | United States | Newark | `gw3.ewr1.slickvpn.com` |
| North America | United States | Palo Alto | `gw1.pao1.slickvpn.com` |
| North America | United States | Palo Alto | `gw2.pao1.slickvpn.com` |
| North America | United States | Palo Alto | `gw3.pao1.slickvpn.com` |
| North America | United States | Phoenix | `gw1.phx2.slickvpn.com` |
| North America | United States | Salt Lake City | `gw2.slc1.slickvpn.com` |
| North America | United States | San Diego | `gw1.san1.slickvpn.com` |
| North America | United States | San Jose | `gw1.sjc2.slickvpn.com` |
| North America | United States | Seattle | `gw1.sea1.slickvpn.com` |
| North America | United States | Seattle | `gw1.sea2.slickvpn.com` |
| North America | United States | St Louis | `gw1.stl1.slickvpn.com` |
| North America | United States | Tampa | `gw1.tpa1.slickvpn.com` |
| North America | United States | Washington | `gw1.iad1.slickvpn.com` |
| North America | United States | Washington | `gw2.iad1.slickvpn.com` |
| North America | United States | Washington | `gw3.iad1.slickvpn.com` |
