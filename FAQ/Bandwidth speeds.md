![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.faq.bandwidth)

You might wonder why your bandwidth is slower in certain situations.

I ran multiple tests using different clients, servers and regions to clarify all this.

## Conclusions

- The further away the VPN server is, the slower the bandwidth will be
- Running Docker on a VM/Windows/OSX brings a serious bottleneck due to virtualization
- The VPN protocol (`VPN_TYPE=openvpn` or `VPN_TYPE=wireguard`) have very little impact. Wireguard does have a more significant impact on low power devices though (+15% speeds).
- Bandwidth fluctuates during the day due to other VPN clients on a particular server
- Some VPN providers may:
  - throttle down the download bandwidth when you run a speedtest (e.g. Mullvad)
  - allocate you less bandwidth if you don't use their proprietary software

### Investigations

#### OpenVPN

- Only when the VPN server is far away, Gluetun's OpenVPN is x4 slower than native openvpn. This might be due to OpenVPN being built for `musl` or due to other libraries such as `openssl` built for `musl` (Alpine).

## Testing

### Setup

- I'm based in Montreal Canada
- I am using Mullvad
- Testing on the following CPUs:
  - Ryzen 5900x running a Windows host
  - Ryzen 2600x running an Arch Linux host

Summary table:

| VPN server | Openvpn host | Speedtest host | Openvpn cores | Download average |
| --- | --- | --- | --- | --- |
| Paris | Gluetun on Linux | Gluetun container | 12 | **50** |
| Paris | Gluetun on Windows | Gluetun container | 6 | 55 |
| Paris | Openvpn on Windows | Windows | 24 | 250 |
| Paris | Openvpn on Windows | Alpine container | 24 | 192 |
| Montreal | Gluetun on Linux | Gluetun container | 12 | **500** (wtf?) |
| Montreal | Gluetun on Windows | Gluetun container | 6 | 107 |
| Montreal | Openvpn on Windows | Windows | 24 | 355 |
| Montreal | Openvpn on Windows | Alpine container | 24 | 375 |
