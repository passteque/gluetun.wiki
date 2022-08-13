## TLDR

1. Follow the steps here: [OpenVPN client certificate](OpenVPN-client-certificate)
1. Follow the steps here: [OpenVPN encrypted key](OpenVPN-encrypted-key)

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=vpnsecure \
-v /yourpath/gluetun:/gluetun \
-e OPENVPN_KEY_PASSPHRASE=abc \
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
      - VPN_SERVICE_PROVIDER=vpnsecure
      - OPENVPN_KEY_PASSPHRASE=abc
      - SERVER_COUNTRIES=Netherlands
    volumes:
      # gluetun directory must contain the certificate
      # as client.crt and the encrypted key as openvpn_encrypted_key
      - ./gluetun:/gluetun
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=vpnsecure`
- `OPENVPN_KEY_PASSPHRASE` is your account password

## Optional environment variables

- `SERVER_REGIONS`: Comma separated list of [regions](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)
- `PREMIUM_ONLY`: `yes` or `no`

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Region | City | Hostname | Premium |
| --- | --- | --- | --- |
| New South Wales | Sydney | `au2.isponeder.com` | ❌ |
| New South Wales | Sydney | `au3.isponeder.com` | ❌ |
| New South Wales | Sydney | `au4.isponeder.com` | ✅ |
| Queensland | Brisbane | `au1.isponeder.com` | ✅ |
| Vienna | Vienna | `at1.isponeder.com` | ✅ |
| Vienna | Vienna | `at2.isponeder.com` | ❌ |
| Brussels Hoofdstedelijk Gewest | Brussel | `be2.isponeder.com` | ❌ |
| Flanders | Zaventem | `be1.isponeder.com` | ❌ |
| Sao Paulo | Sao Paulo | `br1.isponeder.com` | ✅ |
| Ontario | Richmond Hill | `ca1.isponeder.com` | ❌ |
| Ontario | Richmond Hill | `ca2.isponeder.com` | ❌ |
| Quebec | Montréal | `ca3.isponeder.com` | ✅ |
| Capital Region | Ballerup | `dk3.isponeder.com` | ❌ |
| Capital Region | Copenhagen | `dk1.isponeder.com` | ✅ |
| Capital Region | Copenhagen | `dk2.isponeder.com` | ✅ |
| Grand Est | Strasbourg | `fr3.isponeder.com` | ❌ |
| Île-de-France | Paris | `fr1.isponeder.com` | ❌ |
| Île-de-France | Paris | `fr2.isponeder.com` | ❌ |
| Hesse | Frankfurt am Main | `de1.isponeder.com` | ❌ |
| Hesse | Frankfurt am Main | `de2.isponeder.com` | ❌ |
| Hesse | Frankfurt am Main | `de3.isponeder.com` | ❌ |
| Hesse | Frankfurt am Main | `de4.isponeder.com` | ❌ |
| Hesse | Frankfurt am Main | `de6.isponeder.com` | ❌ |
| Hesse | Limburg an der Lahn | `de5.isponeder.com` | ❌ |
| Central and Western | Hong Kong | `hk1.isponeder.com` | ❌ |
| Budapest | Budapest | `hu1.isponeder.com` | ✅ |
| Karnataka | Doddaballapura | `in1.isponeder.com` | ❌ |
| Special Capital Region of Jakarta | Jakarta | `id1.isponeder.com` | ❌ |
| Dublin City | Dublin | `ie1.isponeder.com` | ❌ |
| Tel Aviv | Tel Aviv | `il1.isponeder.com` | ✅ |
| Lombardy | Milan | `it1.isponeder.com` | ✅ |
| Tokyo | Tokyo | `jp2.isponeder.com` | ✅ |
| México | Ampliación San Mateo (Colonia Solidaridad) | `mx1.isponeder.com` | ❌ |
| North Holland | Haarlem | `nl1.isponeder.com` | ❌ |
| South Holland | Naaldwijk | `nl2.isponeder.com` | ❌ |
| Auckland | Auckland | `nz1.isponeder.com` | ❌ |
| Oslo | Oslo | `no1.isponeder.com` | ✅ |
| Stockholm | Stockholm | `no2.isponeder.com` | ✅ |
| Mazovia | Warsaw | `pl1.isponeder.com` | ✅ |
| Bucure?ti | Bucharest | `ro1.isponeder.com` | ✅ |
| Moscow | Moscow | `ru1.isponeder.com` | ✅ |
| Singapore | Singapore | `sg1.isponeder.com` | ✅ |
| Western Cape | Cape Town | `za1.isponeder.com` | ✅ |
| Madrid | Madrid | `es2.isponeder.com` | ❌ |
| Valencia | Valencia | `se1.isponeder.com` | ❌ |
| Stockholm | Stockholm | `se2.isponeder.com` | ✅ |
| Stockholm | Stockholm | `se3.isponeder.com` | ❌ |
| Geneva | Geneva | `ch1.isponeder.com` | ✅ |
| Geneva | Genève | `ch2.isponeder.com` | ✅ |
| Poltavs'ka Oblast' | Kremenchuk | `ua1.isponeder.com` | ✅ |
| Maharashtra | Mumbai | `ae1.isponeder.com` | ✅ |
| Brent | Harlesden | `uk6.isponeder.com` | ❌ |
| England | Kent | `uk3.isponeder.com` | ❌ |
| England | London | `uk2.isponeder.com` | ❌ |
| England | London | `uk4.isponeder.com` | ❌ |
| England | London | `uk5.isponeder.com` | ❌ |
| England | Manchester | `uk7.isponeder.com` | ❌ |
| California | Los Angeles | `us11.isponeder.com` | ❌ |
| California | Los Angeles | `us13.isponeder.com` | ❌ |
| California | Los Angeles | `us14.isponeder.com` | ❌ |
| California | Los Angeles | `us15.isponeder.com` | ❌ |
| California | Los Angeles | `us5.isponeder.com` | ❌ |
| California | Los Angeles | `us6.isponeder.com` | ❌ |
| Georgia | Atlanta | `us8.isponeder.com` | ❌ |
| Georgia | Atlanta | `us9.isponeder.com` | ❌ |
| Illinois | Chicago | `us12.isponeder.com` | ❌ |
| Illinois | Chicago | `us16.isponeder.com` | ❌ |
| Illinois | Chicago | `us4.isponeder.com` | ❌ |
| Illinois | Chicago | `us7.isponeder.com` | ❌ |
| New Jersey | Secaucus | `us1.isponeder.com` | ❌ |
| New York | New York City | `us10.isponeder.com` | ❌ |
| New York | New York City | `us2.isponeder.com` | ❌ |
| California | Los Angeles | `us3.isponeder.com` | ✅ |
