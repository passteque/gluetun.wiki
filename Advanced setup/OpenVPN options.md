## Environment variables

💁 The following environment variables are all optional.

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `OPENVPN_PROTOCOL` | `udp` | `udp` or `tcp` | Network protocol to use, only valid for OpenVPN |
| `OPENVPN_VERSION` | `2.5` | `2.4` or `2.5` | Set the OpenVPN version to run |
| `OPENVPN_VERBOSITY` | `1` | `0` to `6` | Openvpn verbosity level |
| `OPENVPN_FLAGS` | | Openvpn flags | Space delimited openvpn flags to pass to `openvpn` |
| `OPENVPN_ROOT` | `no` | `yes` or `no` | Run OpenVPN as root |
| `VPN_ENDPOINT_IP` | | Valid IP address | Specify a target VPN IP address to use |
| `OPENVPN_CIPHERS` | | i.e. `aes-256-gcm` | Specify a custom cipher to use. It will also set `ncp-disable` if using AES GCM for PIA |
| `OPENVPN_AUTH` | | i.e. `sha256` | Specify a custom auth algorithm to use |
| `OPENVPN_IPV6` | `off` | `on`, `off` | Enable tunneling of IPv6 (only for Mullvad) |
| `OPENVPN_MSSFIX` | `0` | `0` to `9999` | Set the MSS fix parameter. Set to `0` to use the defaults. |
| `VPN_INTERFACE` | `tun0` | Any interface name | Specify a custom network interface name to use |
| `OPENVPN_CERT` | | base64 PEM | OpenVPN certificate content (base64 part only) |
| `OPENVPN_KEY` | | base64 PEM | OpenVPN key (base64 part only) |
| `OPENVPN_ENCRYPTED_KEY` | | base64 PEM | OpenVPN encrypted key (base64 part only) |
| `OPENVPN_KEY_PASSPHRASE` | | | Specify a key passphrase to decrypt an encrypted key |
