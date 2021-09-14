![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.environment-variables)

**TLDR**; only set the 🏁 marked environment variables to get started.

## VPN

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `VPNSP` | `private internet access` | [`custom`](#Custom), `cyberghost`, `fastestvpn`, `hidemyass`, `ivpn`, `mullvad`, `nordvpn`, `privado`, `private internet access`, `privatevpn`, `protonvpn`, `purevpn`, `surfshark`, `torguard`, `"vpn unlimited"`, `vyprvpn`, `wevpn`, `windscribe` | VPN Service Provider. 💁 Note this is more restricted if you use Wireguard |
| `VPN_TYPE` | `openvpn` | `openvpn` or `wireguard` | VPN type to connect to the VPN server |
| `PUBLICIP_FILE` | `/tmp/gluetun/ip` | Any filepath | Filepath to store the public IP address assigned |

### OpenVPN

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `PROTOCOL` | `udp` | `udp` or `tcp` | Network protocol to use, only valid for OpenVPN |
| `OPENVPN_VERSION` | `2.5` | `2.4` or `2.5` | Set the OpenVPN version to run |
| `OPENVPN_VERBOSITY` | `1` | `0` to `6` | Openvpn verbosity level |
| `OPENVPN_FLAGS` | | Openvpn flags | Space delimited openvpn flags to pass to `openvpn` |
| `OPENVPN_ROOT` | `no` | `yes` or `no` | Run OpenVPN as root |
| `OPENVPN_TARGET_IP` | | Valid IP address | Specify a target VPN IP address to use |
| `OPENVPN_CIPHER` | | i.e. `aes-256-gcm` | Specify a custom cipher to use. It will also set `ncp-disable` if using AES GCM for PIA |
| `OPENVPN_AUTH` | | i.e. `sha256` | Specify a custom auth algorithm to use |
| `OPENVPN_IPV6` | `off` | `on`, `off` | Enable tunneling of IPv6 (only for Mullvad) |
| `OPENVPN_MSSFIX` | `0` | `0` to `9999` | Set the MSS fix parameter. Set to `0` to use the defaults. |
| `OPENVPN_INTERFACE` | `tun0` | Any interface name | Specify a custom network interface name to use |

### Wireguard

Note Wireguard is only supported for some VPN service providers.
More Wireguard variables are available depending on the VPN service provider.
The common Wireguard variables are described below.

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `WIREGUARD_PRESHARED_KEY` | | 32 bytes key in base64 format | Optional Wireguard pre-shared key |
| `WIREGUARD_ENDPOINT_PORT` | | `1` to `65535` | Optional Wireguard custom server endpoint port |
| `WIREGUARD_INTERFACE` | `wg0` | Any interface name | Specify a custom network interface name to use |

## VPN service providers

*For all providers below, server location parameters are all optional. By default a random server is picked using the filter settings provided.*

### Mullvad

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your user ID, only required if `VPN_TYPE=openvpn` |
| `COUNTRY` | | Comma separated list of [countries](Mullvad-Servers) | VPN server country |
| `CITY` | | Comma separated list of [cities](Mullvad-Servers) | VPN server city |
| `SERVER_HOSTNAME` | | Comma separated list of [server hostnames](Mullvad-Servers) | Server hostname(s) |
| `ISP` | | Comma separated list of [ISPs](Mullvad-Servers) | VPN server ISP |
| `OPENVPN_PORT` | | `80`, `443` or `1401` for TCP; `53`, `1194`, `1195`, `1196`, `1197`, `1300`, `1301`, `1302`, `1303` or `1400` for UDP. Defaults to TCP `443` and UDP `1194` | Custom VPN port to use |
| `OWNED` | `no` | `yes` or `no` | If the VPN server is owned by Mullvad. Note that `no` includes all servers |
| 🏁 `WIREGUARD_PRIVATE_KEY` | | 32 bytes key in base64 format | Wireguard private key, only required if `VPN_TYPE=wireguard`. Note this is usually specific by user and the same for all servers. |
| 🏁 `WIREGUARD_ADDRESS` | | IP network in the format `xx.xx.xx.xx/xx` | Wireguard interface address, only required if `VPN_TYPE=wireguard`. Note this is usually specific by user and the same for all servers. |
| `WIREGUARD_ENDPOINT_PORT` | | Any port between `1` and `65535` | Wireguard server endpoint port to use |

💡 [Mullvad IPv6 Wiki page](Mullvad)

For **port forwarding**, obtain a port from [here](https://mullvad.net/en/account/#/ports) and add it to `FIREWALL_VPN_INPUT_PORTS`

### Cyberghost

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| 🏁 | | | **See additional setup steps below** |
| `REGION` | | Comma separated list of [Cyberghost regions](Cyberghost-Servers) | VPN server region(s) |
| `CYBERGHOST_GROUP` | | Comma separated list of [server groups](Cyberghost-Servers) | Server group(s) |
| `SERVER_HOSTNAME` | | Comma separated list of [server hostnames](Cyberghost-Servers) | Server hostname(s) |

You need to have your Openvpn private key file accessible to Gluetun, see [Client key](Client-key); and your Openvpn client certificate, see [Client certificate](Client-certificate)

### FastestVPN

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `COUNTRY` | | Comma separated list of [FastestVPN countries](Fastestvpn-Servers) | VPN server country |
| `SERVER_HOSTNAME` | | Comma separated list of [FastestVPN hostnames](Fastestvpn-Servers) | VPN server hostname |

### HideMyAss

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `COUNTRY` | | Comma separated list of [HideMyAss countries](HideMyAss-Servers) | VPN server country |
| `REGION` | | Comma separated list of [HideMyAss regions](HideMyAss-Servers) | VPN server region |
| `CITY` | | Comma separated list of [HideMyAss cities](HideMyAss-Servers) | VPN server city |
| `SERVER_HOSTNAME` | | Comma separated list of [HideMyAss hostnames](HideMyAss-Servers) | VPN server hostname |

### Ivpn

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username, only required if `VPN_TYPE=openvpn` |
| 🏁 `OPENVPN_PASSWORD` | | | Your password, only required if `VPN_TYPE=openvpn` |
| `COUNTRY` | | Comma separated list of [Ivpn countries](Ivpn-Servers) | VPN server country |
| `CITY` | | Comma separated list of [Ivpn cities](Ivpn-Servers) | VPN server city |
| `ISP` | | Comma separated list of [Ivpn ISPs](Ivpn-Servers) | VPN server ISP |
| `SERVER_HOSTNAME` | | Comma separated list of [Ivpn hostnames](Ivpn-Servers) | VPN server hostname |
| 🏁 `WIREGUARD_PRIVATE_KEY` | | 32 bytes key in base64 format | Wireguard private key, only required if `VPN_TYPE=wireguard`. Note this is usually specific by user and the same for all servers. |
| 🏁 `WIREGUARD_ADDRESS` | | IP network in the format `xx.xx.xx.xx/xx` | Wireguard interface address, only required if `VPN_TYPE=wireguard`. Note this is usually specific by user and the same for all servers. |
| `WIREGUARD_ENDPOINT_PORT` | | `2049`, `2050`, `53`, `30587`, `41893`, `48574`, `58237` | Wireguard server endpoint port to use |

### NordVPN

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `REGION` | | Comma separated list of [NordVPN server countries](Nordvpn-servers) | VPN server country |
| `SERVER_NAME` | | | Comma separated list of [server names](Nordvpn-Servers) to choose the VPN server |
| `SERVER_HOSTNAME` | | | Comma separated list of [hostnames](Nordvpn-Servers) to choose the VPN server |
| `SERVER_NUMBER` | | Comma separated list of [server numbers](Nordvpn-servers) | Optional server number. For example `251` for `Italy #251` |

### Privado

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `REGION` | | Comma separated list of [Privado regions](Privado-Servers) | VPN server region |
| `COUNTRY` | | Comma separated list of [Privado countries](Privado-Servers) | VPN server country |
| `CITY` | | Comma separated list of [Privado cities](Privado-Servers) | VPN server city |
| `SERVER_HOSTNAME` | | Comma separated list of [hostnames](Privado-servers) | VPN server hostname |

### Private Internet Access

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `REGION` | | Comma separated list of [regions](Private-Internet-Access-Servers) | VPN server regions |
| `SERVER_HOSTNAME` | | Comma separated list of [server hostnames](Private-Internet-Access-Servers) | Server hostname(s) |
| `SERVER_NAME` | | Comma separated list of [server names](Private-Internet-Access-Servers) | Server name(s) |
| `PIA_ENCRYPTION` | `strong` | `normal`, `strong` or `none` | Encryption preset. ⚠️ `none` disables the `cipher` and `auth` openvpn instructions |
| `OPENVPN_PORT` | | An acceptable port for PIA | Custom VPN port to use |
| `PORT_FORWARDING` | `off` | `on`, `off` | Enable port forwarding on the VPN server |
| `PORT_FORWARDING_STATUS_FILE` | `/tmp/gluetun/forwarded_port` | Any filepath | Filepath to store the forwarded port number |

### Privatevpn

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `COUNTRY` | | Comma separated list of [Privatevpn countries](Privatevpn-Servers) | VPN server country |
| `CITY` | | Comma separated list of [Privatevpn cities](Privatevpn-Servers) | VPN server city |
| `SERVER_HOSTNAME` | | Comma separated list of [Privatevpn hostnames](Privatevpn-Servers) | VPN server hostname |

### Protonvpn

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `COUNTRY` | | | Comma separated list of [countries](Protonvpn-Servers) to choose the VPN server |
| `REGION` | | | Comma separated list of [regions](Protonvpn-Servers) to choose the VPN server |
| `CITY` | | | Comma separated list of [cities](Protonvpn-Servers) to choose the VPN server |
| `SERVER_NAME` | | | Comma separated list of [server names](Protonvpn-Servers) to choose the VPN server |
| `SERVER_HOSTNAME` | | | Comma separated list of [hostnames](Protonvpn-Servers) to choose the VPN server |
| `OPENVPN_PORT` | `1194` for UDP and `443` for TCP | For TCP: `443`, `5995` or `8443`; for UDP: `80`, `443`, `1194`, `4569`, `5060` | Custom VPN port to use |
| `FREE_ONLY` | `off` | `on` or `off` | Only use free tier servers |

### PureVPN

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `REGION` | | Comma separated list of [PureVPN regions](Purevpn-Servers) | VPN server region |
| `COUNTRY` | | Comma separated list of [PureVPN countries](Purevpn-Servers) | VPN server country |
| `CITY` | | Comma separated list of [PureVPN cities](Purevpn-Servers) | VPN server city |
| `SERVER_HOSTNAME` | | Comma separated list of [hostnames](Purevpn-servers) | VPN server hostname |

### Surfshark

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your **service** username, found at the bottom of the [manual setup page](https://account.surfshark.com/setup/manual) |
| 🏁 `OPENVPN_PASSWORD` | | | Your **service** password |
| `REGION` | | Comma separated list of [Surfshark regions](Surfshark-Servers) | VPN server region |
| `SERVER_HOSTNAME` | | Comma separated list of [Surfshark hostnames](Surfshark-Servers) to choose the VPN server | VPN server hostname |

### Torguard

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `COUNTRY` | | Comma separated list of [Torguard countries](Torguard-Servers) | VPN server country |
| `CITY` | | Comma separated list of [Torguard cities](Torguard-Servers) | VPN server city, if any |
| `SERVER_HOSTNAME` | | Comma separated list of [Torguard hostnames](Torguard-Servers) | VPN server hostname |

- 💁 To use Wireguard, use the [Custom provider](#Custom)

### VPN Unlimited (KeepSolid)

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 | | | **See additional setup steps below** |
| `COUNTRY` | | | Comma separated list of [countries](VPN-Unlimited-Servers) to choose the VPN server |
| `REGION` | | | Comma separated list of [regions](VPN-Unlimited-Servers) to choose the VPN server |
| `CITY` | | | Comma separated list of [cities](VPN-Unlimited-Servers) to choose the VPN server |
| `SERVER_HOSTNAME` | | | Comma separated list of [hostnames](VPN-Unlimited-Servers) to choose the VPN server |

- ⚠️ You need to have your Openvpn private key file accessible to Gluetun, see [Client key](Client-key); and your Openvpn client certificate, see [Client certificate](Client-certificate)
- 💁 To use Wireguard, use the [Custom provider](#Custom)

### Vyprvpn

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| `REGION` | | Comma separated list of [VyprVPN regions](Vyprvpn-Servers) | VPN server region(s) |
| `SERVER_HOSTNAME` | | Comma separated list of [VyprVPN hostnames](Vyprvpn-Servers) | VPN server hostname(s) |

💡 [VPN port forwarding](Port-forwarding#VyprVPN)

### WeVPN

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username |
| 🏁 `OPENVPN_PASSWORD` | | | Your password |
| 🏁 | | | **See additional setup steps below** |
| `CITY` | | Comma separated list of [WeVPN cities](WeVPN-Servers) | VPN server city(ies) |
| `SERVER_HOSTNAME` | | Comma separated list of [server hostnames](WeVPN-Servers) | Server hostname(s) |
| `PORT` | | For `tcp`: `53`, `1195`, `1199`, `2018`; for `udp`: `80`, `1194`, `1198` | Custom VPN port to use |

- ⚠️ You need to have your Openvpn private key file accessible to Gluetun, see [Client key](Client-key).
- 💁 To use Wireguard, use the [Custom provider](#Custom)

### Windscribe

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_USER` | | | Your username (get it from a generated config file from [fra.windscribe.com/getconfig/openvpn](https://fra.windscribe.com/getconfig/openvpn)), only required if `VPN_TYPE=openvpn` |
| 🏁 `OPENVPN_PASSWORD` | | | Your password (get it from a generated config file from [fra.windscribe.com/getconfig/openvpn](https://fra.windscribe.com/getconfig/openvpn)), only required if `VPN_TYPE=openvpn` |
| `REGION` | | | Comma separated list of [regions](Windscribe-Servers) to choose the VPN server |
| `CITY` | | | Comma separated list of [cities](Windscribe-Servers) to choose the VPN server |
| `SERVER_HOSTNAME` | | | Comma separated list of [hostnames](Windscribe-Servers) to choose the VPN server |
| `OPENVPN_PORT` | | One from the [this list of ports](https://windscribe.com/getconfig/openvpn) | Custom VPN port to use |
| 🏁 `WIREGUARD_PRIVATE_KEY` | | 32 bytes key in base64 format | Wireguard private key, only required if `VPN_TYPE=wireguard`. Note this is usually specific by user and the same for all servers. |
| 🏁 `WIREGUARD_ADDRESS` | | IP network in the format `xx.xx.xx.xx/xx` | Wireguard interface address, only required if `VPN_TYPE=wireguard`. Note this is usually specific by user and the same for all servers. |
| `WIREGUARD_ENDPOINT_PORT` | | `53`, `80`, `123`, `443`, `1194`, `65142` | Wireguard server endpoint port to use |

### Custom

The `custom` VPN 'service provider' is to support [custom configuration files for OpenVPN](Openvpn-file) and
custom configurations for Wireguard.

The following variables are available for OpenVPN (only if `VPNTYPE=openvpn`):

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `OPENVPN_CUSTOM_CONFIG` | | File path | The path to your OpenVPN configuration file |

On top of the existing [Wireguard variables](#Wireguard), the following variables are available for Wireguard (only if `VPNTYPE=wireguard`):

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| 🏁 `WIREGUARD_ENDPOINT_IP` | | Endpoint IP address | The server endpoint IP address |
| 🏁 `WIREGUARD_ENDPOINT_PORT` | | Endpoint port | The server endpoint port, usually `51820` |
| 🏁 `WIREGUARD_PUBLIC_KEY` | | Wireguard public key | The server public key |
| 🏁 `WIREGUARD_PRIVATE_KEY` | | 32 bytes key in base64 format | Wireguard private key |
| 🏁 `WIREGUARD_ADDRESS` | | IP network in the format `xx.xx.xx.xx/xx` | Wireguard interface address |

## DNS over TLS

None of the following values are required.

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `DOT` | `on` | `on`, `off` | Activate DNS over TLS with Unbound |
| `DOT_PROVIDERS` | `cloudflare` | `cloudflare`, `google`, `quad9`, `quadrant`, `cleanbrowsing` | Comma delimited list of DNS over TLS providers |
| `DOT_CACHING` | `on` | `on`, `off` | Unbound caching |
| `DOT_IPV6` | `off` | `on`, `off` | DNS IPv6 resolution |
| `DOT_PRIVATE_ADDRESS` | All private CIDRs ranges | | Comma separated list of CIDRs or single IP addresses Unbound won't resolve to. Note that the default setting prevents DNS rebinding |
| `DOT_VERBOSITY` | `1` | `0` to `5` | Unbound verbosity level |
| `DOT_VERBOSITY_DETAILS` | `0` | `0` to `4` | Unbound details verbosity level |
| `DOT_VALIDATION_LOGLEVEL` | `0` | `0` to `2` | Unbound validation log level |
| `DNS_UPDATE_PERIOD` | `24h` | i.e. `0`, `30s`, `5m`, `24h` | Period to update block lists and cryptographic files and restart Unbound. Set to `0` to deactivate updates |
| `BLOCK_MALICIOUS` | `on` | `on`, `off` | Block malicious hostnames and IPs with Unbound |
| `BLOCK_SURVEILLANCE` | `off` | `on`, `off` | Block surveillance hostnames and IPs with Unbound |
| `BLOCK_ADS` | `off` | `on`, `off` | Block ads hostnames and IPs with Unbound |
| `UNBLOCK` | |i.e. `domain1.com,x.domain2.co.uk` | Comma separated list of domain names to leave unblocked with Unbound |
| `DNS_PLAINTEXT_ADDRESS` | `1.1.1.1` | Any IP address | IP address to use as DNS resolver if `DOT` is `off` |
| `DNS_KEEP_NAMESERVER` | `off` | `on` or `off` | Keep the nameservers in /etc/resolv.conf untouched, but disabled DNS blocking features |

## Firewall and routing

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `FIREWALL` | `on` | `on` or `off` | Turn on or off the container built-in firewall. You should use it for **debugging purposes** only. |
| `FIREWALL_VPN_INPUT_PORTS` | | i.e. `1000,8080` | Comma separated list of ports to allow from the VPN server side (useful for **vyprvpn** port forwarding) |
| `FIREWALL_INPUT_PORTS` | | i.e. `1000,8000` | Comma separated list of ports to allow through the default interface. This seems needed for Kubernetes sidecars. |
| `FIREWALL_DEBUG` | `off` | `on` or `off` | Prints every firewall related command. You should use it for **debugging purposes** only. |
| `FIREWALL_OUTBOUND_SUBNETS` | | i.e. `192.168.1.0/24,192.168.10.121,10.0.0.5/28` | Comma separated subnets that Gluetun and the containers sharing its network stack are allowed to access. This involves firewall and routing modifications. |

## Shadowsocks

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `SHADOWSOCKS` | `off` | `on`, `off` | Enable the internal Shadowsocks proxy |
| `SHADOWSOCKS_LOG` | `off` | `on`, `off` | Enable logging |
| `SHADOWSOCKS_ADDRESS` | `:8388` | Listening address | Internal listening address for Shadowsocks |
| `SHADOWSOCKS_PASSWORD` | |  | Password to use to connect to Shadowsocks |
| `SHADOWSOCKS_CIPHER` | `chacha20-ietf-poly1305` | `chacha20-ietf-poly1305`, `aes-128-gcm`, `aes-256-gcm` | AEAD Cipher to use for Shadowsocks |

## HTTP proxy

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `HTTPPROXY` | `off` | `on`, `off` | Enable the internal HTTP proxy |
| `HTTPPROXY_LOG` | `off` | `on` or `off` | Logs every tunnel requests |
| `HTTPPROXY_PORT` | `8888` | `1024` to `65535` | Internal port number for the HTTP proxy to listen on |
| `HTTPPROXY_USER` | | | Username to use to connect to the HTTP proxy |
| `HTTPPROXY_PASSWORD` | | | Password to use to connect to the HTTP proxy |
| `HTTPPROXY_STEALTH` | `off` | `on` or `off` | Stealth mode means HTTP proxy headers are not added to your requests |

## System

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `TZ` | | i.e. `Europe/London` | Specify a timezone to use to have correct log times |
| `PUID` | `1000` | | User ID to run as non root and for ownership of files written |
| `PGID` | `1000` | | Group ID to run as non root and for ownership of files written |

## HTTP Control server

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `HTTP_CONTROL_SERVER_PORT` | `8000` | `1` to `65535` | Listening port for the HTTP control server |
| `HTTP_CONTROL_SERVER_LOG` | `on` | `on` or `off` | Enable logging of HTTP requests |

## Other

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `PUBLICIP_PERIOD` | `12h` | Valid duration | Period to check for public IP address. Set to `0` to disable. |
| `VERSION_INFORMATION` | `on` | `on`, `off` | Logs a message indicating if a newer version is available once the VPN is connected |
| `UPDATER_PERIOD` | `0` | Valid duration string such as `24h` | Period to update all VPN servers information in memory and to /gluetun/servers.json. Set to `0` to disable. This does a burst of DNS over TLS requests, which may be blocked if you set `BLOCK_MALICIOUS=on` for example. |
