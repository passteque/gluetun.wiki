![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.port-forwarding)

⚠️ This is about VPN server side port forwarding and not port publishing for your Gluetun setup using Docker. If you are looking for port publishing, check [this page](Port-mapping) out.

## Providers

⚠️ not all VPN providers support VPN server side port forwarding.

### Private Internet Access

⚠️ port forwarding with PIA is not really working for some reason. This is not a gluetun issue, but a PIA one. It seems to only work for port forwarding for torrenting applications, not sure why, maybe they run deep packet inspection on the forwarded port.

When `PORT_FORWARDING=on`, a port will be forwarded on the VPN server side and written to the file specified by `PORT_FORWARDING_STATUS_FILE=/tmp/gluetun/forwarded_port`.

It can be useful to mount this file as a volume to read it from other containers, for example to configure a torrenting client.

You will keep the same forwarded port for 60 days as long as you bind mount the `/gluetun` directory.

You can also use the [HTTP control server](HTTP-Control-server#OpenVPN) to get the port forwarded.

### VyprVPN

By default, VyprVPN does not forward any port.

You need to disable the NAT firewall in the Manage services section of your account at [account.vyprvpn.com](https://account.vyprvpn.com/) ([source](https://support.vyprvpn.com/hc/en-us/articles/360039668472-Does-VyprVPN-support-Port-Forwarding-)).

All the ports will then be forwarded to you, so it's like you are running alone on the VPN server.

Therefore, you only need to allow these ports through the gluetun firewall by setting the ports you need in `FIREWALL_VPN_INPUT_PORTS`.
For example `FIREWALL_VPN_INPUT_PORTS=8000,9000`.

### Windscribe

1. Follow the [Windscribe instructions](https://windscribe.com/support/article/37/what-is-ephemeral-port-forwarding-and-how-to-use-it)
1. In your container configuration, set `FIREWALL_VPN_INPUT_PORTS` to the port you have been assigned, e.g. `FIREWALL_VPN_INPUT_PORTS=8099`
1. Start/Restart the container and it should be ready

### Mullvad

1. Assign a port to be forwarded through their web user interface
1. In your container configuration, set `FIREWALL_VPN_INPUT_PORTS` to the port you have been assigned, e.g. `FIREWALL_VPN_INPUT_PORTS=8099`
1. Start/Restart the container and it should be ready

### Other

I am not aware, feel free to create a Github issue or discussion so I can document it here!

## Deluge

[@jawilson](https://github.com/jawilson) developed a plugin to automagically update the forwarded port in Deluge: [**deluge-piaportplugin**](https://github.com/jawilson/deluge-piaportplugin)

Feel free to thank him on his repository 👍

## Test it

Assuming:

- your gluetun container name is `gluetun`
- your VPN public IP address is `99.99.99.99`
- your VPN port forwarded is `8888`

You can test it with:

```sh
docker exec -it gluetun /bin/sh
# Change amd64 to your CPU architecture
wget -qO port-checker https://github.com/qdm12/port-checker/releases/download/v0.3.0/port-checker_0.3.0_linux_amd64
chmod +x port-checker
./port-checker -port 8888
```

Then in your browser, access [http://99.99.99.99:8888](http://99.99.99.99:8888).

It should show you your browser IP address and user agent.
You should also see the request logged in the port-checker output.

Finally, back to the terminal, press `CTRL+C` to stop port-checker and enter `exit` to quit the interactive shell in `gluetun`.
