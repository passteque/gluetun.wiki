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

If you use Docker Compose or Docker Swarm, you can optionally use a [Docker secret file](https://docs.docker.com/engine/swarm/secrets/), using the secret name `openvpn_clientcrt`.

For example:

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    # ...
    secrets:
      - openvpn_clientcrt

secrets:
  openvpn_clientcrt:
    file: ./client.crt
```

💁 This is really more of an option than a necessity, since all these sensitive inputs are read by gluetun and then written as files in the container, and gluetun already takes care of unsetting sensitive variables like `OPENVPN_USER` at start.

If you need it, you can also change the default client certificate secret file path (`/run/secrets/openvpn_clientcrt`) by setting `-e OPENVPN_CLIENTCRT_SECRETFILE=/run/secrets/anothername` for example, where the secret would then need to be `anothername` instead of `openvpn_clientcrt`.
