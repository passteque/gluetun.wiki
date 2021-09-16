![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.client-key)

🛑 These instructions are only for specific VPN providers, such as Cyberghost and VPN Unlimited. You should not read this if it not mentioned.

Your client key is usually of the form:

```pem
-----BEGIN PRIVATE KEY-----
...
...
-----END PRIVATE KEY-----
```

It may be given to you as a separate file or inlined in your Openvpn configuration file by your VPN service provider.

First, you need to take your key (from its start line `-----BEGIN PRIVATE KEY-----` to `-----END PRIVATE KEY-----`) and place it in a file on your host that we name `client.key`.

The easiest path is to bind mount it in gluetun in the `/gluetun` directory, so you can:

1. Move `client.key` to `/yourpath/gluetun/client.key` on your host
1. Run gluetun bind mounting `-v /yourpath/gluetun:/gluetun`
