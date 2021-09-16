![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.servers.updating)

## Pre-requisites

- Use Docker images `latest` or superior to release tag `v3.2.0`
- Bind mount the directory `/gluetun` of the container as this is where persistent server information is stored (in /gluetun/servers.json). For example you can use `-v /yourpath:/gluetun` in a `docker run` command.

## Update mechanism

The update mechanism works for all VPN service providers, and merges information built in the program of the Docker image with the information persisted in your `/gluetun/servers.json` file. For each provider, it takes the most recent information and discards the older one. That way you can either pull the Docker image or update the servers information yourself.

## Periodic update

The best way is to set the environment variable `UPDATE_PERIOD=24h` for example, which is disabled by default. This means every 24 hours, after the tunnel is ready, the container will update all the servers information for all service providers.

⚠️ This does *a lot* of DNS requests (especially for Cyberghost and Windscribe)

💁 This will be changed to update the servers information for the vpn service provider you currently use in the future

## CLI operation

You can run the docker container in CLI operation, check the possible options with:

```sh
docker run -it --rm qmcgaw/gluetun update -help
```

To update your servers.json file with, for example `mullvad`, use:

```sh
docker run -it --rm -v /yourpath:/gluetun qmcgaw/gluetun update -enduser -mullvad
```

Note that this operation is very quick 🚀 for some providers (`pia`, `mullvad`, `nordvpn`, ...) and very slow 🐢 for other providers (`cyberghost`, `windscribe`, ...).

⚠️ This will show your ISP/Government/Sniffing actors that you access some VPN service providers and try to resolve their server hostnames.
That might not be the best solution depending on your location. Plus some of the requests might be blocked, hence not allowing certain server information to be updated.
