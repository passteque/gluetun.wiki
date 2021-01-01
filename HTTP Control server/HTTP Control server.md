![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.httpcontrolserver)

The HTTP control server allows to obtain and modify the state of the container without restarting it.

## Setup

A built-in HTTP server listens on port `8000` to modify the state of the container.

To access it, simply publish this port for the container, for example: `-p 8000:8000/tcp`.

We assume every request described in the following is run on `http://<your-docker-host-ip>:8000` as base.

## OpenVPN

The HTTP control server allows to modify the state of OpenVPN, which is the subprocess responsible for your VPN connection.

- HTTP GET to `/v1/openvpn/status` to obtain the current status of Openvpn, such as `{"status":"running"}`
- HTTP PUT to `/v1/openvpn/status` with a body `{"status":"running"}` to start Openvpn
- HTTP PUT to `/v1/openvpn/status` with a body `{"status":"stopped"}` to stop Openvpn
- HTTP GET to `/v1/openvpn/portforwarded` to obtain the port forwarded such as `{"port":5914}`

## DNS

The HTTP control server allows to modify the state of Unbound, which is the subprocess responsible for DNS over TLS.

- HTTP GET to `/v1/dns/status` to obtain the current status of Unbound, such as `{"status":"running"}`
- HTTP PUT to `/v1/dns/status` with a body `{"status":"running"}` to start Unbound
- HTTP PUT to `/v1/dns/status` with a body `{"status":"stopped"}` to stop Unbound
