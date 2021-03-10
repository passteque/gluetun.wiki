![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.openvpn-file)

You can use an Openvpn configuration file instead of using the built in providers.

## Warnings

- The [setup](#Setup) is a bit more complicated
- There is some [implicit behavior](#Implicit-behavior) that you should be aware of.
- If you encounter any issue, please first [open a discussion](https://github.com/qdm12/gluetun/discussions/new) and then, if it's a valid issue, [open an issue](https://github.com/qdm12/gluetun/issues/new/choose).
- My support will be limited from my part as I can't help everyone with VPN providers or private VPN servers I am not familiar with.
- If you want a smooth experience, [create an issue to support a new provider](https://github.com/qdm12/gluetun/issues/new?assignees=&labels=%3Abulb%3A+New+provider&template=provider.md&title=VPN+provider+support%3A+NAME+OF+THE+PROVIDER), it usually takes 1 to 2 weeks to implement it.

## Setup

In the following we assume your custom openvpn configuration file is named `custom.conf`.

1. You need to inline other files into `custom.conf`. For example if you have a `ca.crt` file, you have to inline it as:

    ```conf
    <ca>
    -----BEGIN CERTIFICATE-----
    MIIGIzCCBAu...
    ...
    ...mJ7nXe5
    -----END CERTIFICATE-----
    </ca>
    ```

    💡 You can ignore `update-resolv-conf` files as these are ignored in the program.

    Feel free to [open a discussion if you need help doing so](https://github.com/qdm12/gluetun/discussions/new).

1. Replace the VPN server hostname by one of its IP addresses. In `custom.conf`, find the line starting with `remote`. The second field is the VPN server hostname. If it is not an IP address, you need to DNS resolve it, for example with `nslookup domain.com` and replace the hostname field with one of its corresponding IP addresses. This is the case as gluetun's firewall is designed not to leak anything including an initial DNS resolution when starting.
1. Bind mount your `custom.conf` file to (for example) `/gluetun/custom.conf`
1. Set the environment variable `OPENVPN_CUSTOM_CONFIG=/gluetun/custom.conf`
1. The environment variables `OPENVPN_USER` and `OPENVPN_PASSWORD` are not enforced but should be set if you use authentication.
1. Relative file paths specified in your openvpn configuration file **will not work** as the file is copied and transformed at runtime.
1. Run the container

## Implicit behavior

Although you bind mount an Openvpn configuration file, it is read and its final modified version is written to /tmp/target.ovpn. The following are modified

- DNS related instructions such as `up update-resolv-conf` and `down update-resolv-conf` are removed as the container uses DNS over TLS with Unbound
- If you have multiple `remote` instructions, only the first one is taken into account.
- The following values are added:

    ```conf
    mute-replay-warnings
    auth-nocache
    pull-filter ignore "auth-token"
    pull-filter ignore "ping-restart"
    auth-retry nointeract
    suppress-timestamps
    ```

- The following instructions are overriden by settings read from environment variables, if set:

    ```conf
    verb
    cipher
    auth
    mssfix
    ```

- If `OPENVPN_IPV6` is `off`, the following instructions are added:

    ```conf
    pull-filter ignore "route-ipv6"
    pull-filter ignore "ifconfig-ipv6"
    ```

    And the instruction `tun-ipv6` is removed, if any.
