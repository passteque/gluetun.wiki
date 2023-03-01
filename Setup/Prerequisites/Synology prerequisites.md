![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.synology)

On some Synology devices, it is required to re-install the `tun` kernel module on your host **at every boot**.

To do so, open a terminal and enter:

```sh
sudo insmod /lib/modules/tun.ko
```

You might want to setup a startup command to install this `tun` device after a reboot.

- For DSM **>= 7.1**, simply run `insmod /lib/modules/tun.ko` once and it should load on every boot (see [#1296](https://github.com/qdm12/gluetun/issues/1296))
- For DSM **7.0**, write a systemd unit file `/etc/systemd/system/tun.service` with content:

    ```ini
    [Unit]
    Description=Run tun at startup
    After=network.target

    [Service]
    Type=simple
    User=root
    ExecStart=/sbin/insmod /lib/modules/tun.ko
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target
    ```

    And **then run**: `sudo systemctl enable /etc/systemd/system/tun.service`

    Thanks to [@martinbjeldbak](https://github.com/martinbjeldbak)

- For DSM **< 7.0**, [write a shell script to run as root at boot](https://help.synology.com/developer-guide/integrate_dsm/run_with_system_boot.html) with for example:

    ```sh
    #!/bin/sh
    insmod /lib/modules/tun.ko
    ```
