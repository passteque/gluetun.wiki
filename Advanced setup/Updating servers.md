![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.servers.updating)

## Pre-requisites

- Use Docker images `latest` or superior to release tag `v3.2.0`
- Bind mount the directory `/gluetun` of the container as this is where persistent server information is stored (in /gluetun/servers.json). For example you can use `-v /yourpath:/gluetun` in a `docker run` command.

## Update mechanism

Gluetun merges at start the information built in the program of the Docker image with the information persisted in your `/gluetun/servers.json` file.
For each VPN provider, it takes the most recent information and discards the older one. That way you can either pull the Docker image or update the servers information yourself.

The update mechanism works for any of the VPN service providers supported.

This mechanism is actually quite complex, and, depending on the provider, can be:

- Download a Zip file, extract and parse every configuration files
- Download a structured list of servers from the provider web API
- Download and scrape the provider website to get a list of servers

All this logic is coded in Gluetun and ready to be used so you can update your `/gluetun/servers.json` file.

## Periodic update

The best way is to set the environment variable `UPDATER_PERIOD=24h` for example, which is disabled by default. This means every 24 hours, after the tunnel is ready, the container will update the servers information for the chosen service providers.
The update can work for all VPN service providers but defaults to the VPN provider chosen at container start.
You can modify the VPN service providers to update data for with `UPDATER_VPN_SERVICE_PROVIDERS`.

⚠️ This does *a lot* of DNS requests (especially for Cyberghost and Windscribe)

## CLI operation

You can run the docker container in CLI operation, check the possible options with:

```sh
docker run -it --rm qmcgaw/gluetun update -help
```

To update your servers.json file with, for example `mullvad`, use:

```sh
docker run -it --rm -v /yourpath:/gluetun qmcgaw/gluetun update -enduser -providers mullvad
```

Note that this operation is very quick 🚀 for some providers (`private internet access`, `mullvad`, `nordvpn`, ...) and very slow 🐢 for other providers (`cyberghost`, `windscribe`, ...).

⚠️ This will show your ISP/Government/Sniffing actors that you access some VPN service providers and try to resolve their server hostnames.
That might not be the best solution depending on your location. Plus some of the requests might be blocked, hence not allowing certain server information to be updated.

You can also run this with `docker-compose` using:

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    volumes:
      /yourpath:/gluetun
    command: update -enduser -providers mullvad
```
