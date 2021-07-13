![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.connect-to-gluetun)

There are various ways to connect a container or device to Gluetun, as described below.

💡 If you are connecting containers to Gluetun's network stack, you might want to also check the section on how to [access ports of containers connected to Gluetun](#Access-ports-of-containers-connected-to-Gluetun)

## Container in the same docker-compose.yml

Add `network_mode: "service:gluetun"` to your second container so that it uses the `gluetun` network stack.

There is no need for `depends_on`.

## External container to Gluetun

Add `--network=container:gluetun` when launching the container, provided Gluetun is already running.

## Container in another docker-compose.yml

Add `network_mode: "container:gluetun"` to your *docker-compose.yml*, provided Gluetun is already running.

## Devices with the HTTP proxy

This is useful for some clients such as Chrome, Firefox or Kodi.

⚠️ This is fine to use as long as you connect to Gluetun within your network. Your credentials and plaintext traffic (non HTTPS) are left unencrypted from your client device to gluetun. You might want to use Shadowsocks instead which tunnels UDP as well as TCP and encrypts your entire traffic.

1. Setup an HTTP proxy client, such as [SwitchyOmega for Chrome](https://chrome.google.com/webstore/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif?hl=en)
1. Ensure the Gluetun container is launched with:
    - the environment variable `-e HTTPPROXY=on`
    - the port `8888` published `-p 8888:8888/tcp`
1. With your HTTP proxy client, connect to the Docker host (i.e. `192.168.1.10`) on port `8888`. You need to enter your credentials if you set them with `HTTPPROXY_USER` and `HTTPPROXY_PASSWORD`. Note that Chrome does not support authentication.
1. If you set `HTTPPROXY_LOG` to `on`, more information will be logged in the Docker logs.

## Devices with the Shadowsocks proxy

1. Setup a Shadowsocks proxy client, there is a list of [ShadowSocks clients for **all platforms**](https://shadowsocks.org/en/download/clients.html)
    - **note** some clients do not tunnel UDP so your DNS queries will be done locally and not through Gluetun and its built in DNS over TLS
    - Clients that support such UDP tunneling are, as far as I know:
        - iOS: Potatso Lite
        - OSX: ShadowsocksX
        - Android: Shadowsocks by Max Lv
1. Ensure the Gluetun container is launched with:
    - the environment variable `-e SHADOWSOCKS=on`
    - the port `8388` published for both tcp and udp `-p 8388:8388/tcp -p 8388:8388/udp`
1. With your Shadowsocks proxy client
    - Enter the Docker host (i.e. `192.168.1.10`) as the server IP
    - Enter port TCP (and UDP, if available) `8388` as the server port
    - Use the password you have set with `SHADOWSOCKS_PASSWORD`
    - Choose the encryption method/algorithm to the method you specified in `SHADOWSOCKS_METHOD`
1. If you set `SHADOWSOCKS_LOG` to `on`, (a lot) more information will be logged in the Docker logs

## Access ports of containers connected to Gluetun

### General case

In example, to access port `8000` of container `xyz`  and `9000` of container `abc` connected to Gluetun, publish ports `8000` and `9000` for the Gluetun container and access them as you would with any other container

### Containers in the same docker-compose.yml

In example, to access port `8000` of container `xyz`  and `9000` of container `abc` connected to Gluetun, publish port `8000` and `9000` for the Gluetun container.
The docker-compose.yml file would look like:

```yml
version: "3.7"
services:
  gluetun:
    image: qmcgaw/gluetun
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - OPENVPN_USER=js89ds7
      - OPENVPN_PASSWORD=8fd9s239G
    ports:
      - 8000:8000/tcp
      - 9000:9000/tcp
  abc:
    image: abc
    container_name: abc
    network_mode: "service:gluetun"
  xyz:
    image: xyz
    container_name: xyz
    network_mode: "service:gluetun"
```
