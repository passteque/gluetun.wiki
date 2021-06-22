The following document explains different aspects of gluetun and how it works.

## Server information

Gluetun works by using IP addresses directly to connect to VPN servers, instead of VPN server hostnames.

This is like so to avoid leaking a DNS resolution out of the VPN at start (to resolve `vpn.domain.com` to an IP address).
Otherwise your ISP/government/other could know which VPN server you are connecting to, or at best see you use encrypted DNS queries.

The program comes with more than 10,000 IP addresses built in the program, split for each VPN provider supported.

These however can get outdated. In this case, you have multiple options:

- Pull the latest Docker image `docker pull qmcgaw/gluetun`. I update myself the server information *hardcoded* in the program from time to time, so you will get new ones by updating gluetun.
- Follow the [Updating Servers](Updating-Servers#cli-operation) guide if none of the servers work. Ideally, you can still find one VPN server working, connect to it and just set `-e UPDATE_PERIOD=24h` so server information is fully updated every 24 hours. On a container restart or settings change, gluetun will pick up the server information you just updated from `/gluetun/servers.json` and use it.
