![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.setup.synology)

On some Synology devices, it is required to re-install the `tun` kernel module on your host **at every boot**.

To do so, open a terminal and enter:

```sh
sudo insmod /lib/modules/tun.ko
```

You might want to [write a shell script to run as root at boot](https://help.synology.com/developer-guide/integrate_dsm/run_with_system_boot.html) with for example:

```sh
#!/bin/sh
insmod /lib/modules/tun.ko
```
