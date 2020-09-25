# OpenVPN

The HTTP control server allows to modify the state of OpenVPN, which is the subprocess responsible for your VPN connection.

## Restart

Sending an HTTP GET request to `http://<your-docker-host-ip>:8000/openvpn/actions/restart` restarts the OpenVPN process

## Port forwarding

Sending an HTTP GET request to `http://<your-docker-host-ip>:8000/openvpn/portforwarded` returns the port forwarded in a JSON object, for example:

```json
{"port":5914}
```
