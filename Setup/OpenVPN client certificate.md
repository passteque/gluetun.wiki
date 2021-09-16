![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.client-certificate)

🛑 These instructions are only for specific VPN providers, such as Cyberghost. You should not read this if it not mentioned.

Your client certificate is usually of the form:

```pem
-----BEGIN CERTIFICATE-----
...
...
-----END CERTIFICATE-----
```

It may be given to you as a separate file or inlined in your Openvpn configuration file by your VPN service provider.

First, you need to take your client certificat (from its start line `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----`) and place it in a file on your host that we name `client.crt`

The easiest path is to bind mount it in gluetun in the `/gluetun` directory, so you can:

1. Move `client.crt` to `/yourpath/gluetun/client.crt` on your host
1. Run gluetun bind mounting `-v /yourpath/gluetun:/gluetun`
