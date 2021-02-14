![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.port-forwarding)

⚠️ This is about VPN server side port forwarding and not port publishing for your Gluetun setup using Docker.

## Private Internet Access

When `PORT_FORWARDING=on`, a port will be forwarded on the VPN server side and written to the file specified by `PORT_FORWARDING_STATUS_FILE=/tmp/gluetun/forwarded_port`.

It can be useful to mount this file as a volume to read it from other containers, for example to configure a torrenting client.

You will keep the same forwarded port for 60 days as long as you bind mount the `/gluetun` directory.

You can also use the [HTTP control server](HTTP-Control-server#OpenVPN) to get the port forwarded.

💡 [Using Deluge?](#Deluge)

## VyprVPN

VyprVPN forwards all ports to your machine when you connect to them.

Therefore, you only need to allow these ports through the firewall by setting the ports you need in `FIREWALL_VPN_INPUT_PORTS`. For example `FIREWALL_VPN_INPUT_PORTS=8000,9000`.

💡 [Using Deluge?](#Deluge)

## Other VPN providers

Some of the VPN providers also support VPN server side port forwarding such as Mullvad and VyprVPN, but the port setup is usually done through their UI or all ports are forwarded.

You have however to set the environment variable `FIREWALL_VPN_INPUT_PORTS` to the ports you want to be accessible from the VPN incoming traffic. For example `FIREWALL_VPN_INPUT_PORTS=2000,8080`.

💡 [Using Deluge?](#Deluge)

## Deluge

[@jawilson](https://github.com/jawilson) developed a plugin to automagically update the forwarded port in Deluge: [**deluge-piaportplugin**](https://github.com/jawilson/deluge-piaportplugin)

Feel free to thank him on his repository 👍
