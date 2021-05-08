![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.servers.readme)

## Servers Readme

This directory contains tables of servers information at the time of writing this document.
It also contains [a document describing how to update your server information locally](Updating-Servers).

💁 For each VPN provider there is a corresponding document, such as [Windscribe Servers](Windscribe-Servers).

### Obtain up to date information

⚠️ The servers information in the Wiki might get outdated, so you have the following options to obtain up to date information:

1. [Try environment variables](Try-environment-variables)
1. [Check the source](Check-the-source)
1. [Check your servers.json](Check-your-servers.json)

#### Try environment variables

You can try environment variables, such as setting `REGION=somevalue` and the program will exit, stating which options are available depending on the VPN service provider selected. For example:

```sh
docker run -it --rm -e VPNSP=mullvad -e OPENVPN_USER=abc -e CITY=dummy qmcgaw/gluetun
```

will give you

```log
ERROR environment variable "CITY": invalid values found: value "dummy" at position 1: possible values are: Adelaide, Amsterdam, Athens, Atlanta GA, Auckland, Belgrade, Brisbane, Brussels, Bucharest, Budapest, Canberra, Chicago IL, Chisinau, Copenhagen, Dallas TX, Denver CO, Dubai, Dublin, Frankfurt, Gothenburg, Helsingborg, Helsinki, Hong Kong, London, Los Angeles CA, Luxembourg, Madrid, Malmö, Manchester, Melbourne, Miami FL, Milan, Montreal, New York NY, Nis, Oslo, Paris, Perth, Phoenix AZ, Prague, Raleigh NC, Riga, Salt Lake City UT, San Jose CA, Sao Paulo, Seattle WA, Secaucus NJ, Singapore, Sofia, Stockholm, Sydney, Tel Aviv, Tirana, Tokyo, Toronto, Vancouver, Vienna, Warsaw, Zurich
INFO Shutdown successful
```

#### Check the source

There is an `internal/constants` directory containing coded server information for each VPN service provider.

For example there is [`internal/constants/mullvad.go`](https://github.com/qdm12/gluetun/blob/master/internal/constants/mullvad.go) containing server information for Mullvad.

```go
func MullvadServers() []models.MullvadServer {
	return []models.MullvadServer{
		{Country: "Albania", City: "Tirana", ISP: "iRegister", Owned: false, IPs: []net.IP{{31, 171, 154, 210}}, IPsV6: []net.IP{{0x2a, 0x4, 0x27, 0xc0, 0xff, 0xff, 0xff, 0xff, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x1f}}},
    // ...
    // ...
		{Country: "United Arab Emirates", City: "Dubai", ISP: "M247", Owned: false, IPs: []net.IP{{45, 9, 249, 34}}, IPsV6: []net.IP{{0x20, 0x1, 0xa, 0xc8, 0x0, 0x81, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x1f}}},
	}
}
```

- For the latest image `qmcgaw/gluetun`, you can check the master branch in [its constants directory](https://github.com/qdm12/gluetun/tree/master/internal/constants)
- For tagged images `qmcgaw/gluetun:v3.x.x`, you can check the constants directory in the corresponding tree for example at [github.com/qdm12/gluetun/tree/v3.17.0/internal/constants](https://github.com/qdm12/gluetun/tree/v3.17.0/internal/constants) for release image tag `v3.17.0`

⚠️ Note that if you update the server information yourself more recently than the server information in the source code, this approach does not work and your `servers.json` file takes precedence. See the section below in this case.

#### Check your servers.json

If you [update your server information yourself](Updating-Servers), you need to check the `servers.json` file in your directory bind mounted at `/gluetun`.

It contains indented JSON formatted servers information, so you can read through it to find possible values.

For example:

```sh
cat gluetun/servers.json
```

Would give:

```json
{
  "version": 1,
  "cyberghost": {
    "version": 1,
    "timestamp": 1620491290,
    "servers": [
      {
        "region": "Algeria",
        "group": "Premium TCP Europe",
        "ips": [
          "176.125.228.131",
          "176.125.228.133",
          "176.125.228.135",
          "176.125.228.136",
          "176.125.228.138",
          "176.125.228.139",
          "176.125.228.141",
          "176.125.228.142",
          "176.125.228.143",
          "176.125.228.144"
        ]
      },
      // ...
    ]
  },
  // ...
}
```
