# DNS over TLS

The HTTP control server allows to modify the state of Unbound, which is the subprocess responsible for DNS over TLS.

## Restart

Sending an HTTP GET request to `http://<your-docker-host-ip>:8000/unbound/actions/restart` triggers a re-download of the DNS files (crypto and block lists) and restarts the unbound process
