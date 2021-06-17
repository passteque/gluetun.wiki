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

If you use Docker Compose or Docker Swarm, you can optionally use a [Docker secret file](https://docs.docker.com/engine/swarm/secrets/), using the secret name `openvpn_clientkey`.

For example:

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    # ...
    secrets:
      - openvpn_clientkey

secrets:
  openvpn_clientkey:
    file: ./client.key
```

💁 This is really more of an option than a necessity, since all these sensitive inputs are read by gluetun and then written as files in the container, and gluetun already takes care of unsetting sensitive variables like `OPENVPN_USER` at start.

If you need it, you can also change the default client key secret file path (`/run/secrets/openvpn_clientkey`) by setting `-e OPENVPN_CLIENTKEY_SECRETFILE=/run/secrets/anothername` for example, where the secret would then need to be `anothername` instead of `openvpn_clientkey`.
