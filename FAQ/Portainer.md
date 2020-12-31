![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.faq.portainer)

## Iptables permission

If you use Portainer to run the container and get the error:

```
2020-05-03T09:04:11.283Z	ERROR	failed executing "-P INPUT ACCEPT": iptables v1.8.3 (legacy): can't initialize iptables table `filter': Permission denied (you must be root)
Perhaps iptables or your kernel needs to be upgraded.: exit status 3```
```

This might be because portainer does not set the `--cap_add=NET_ADMIN` successfully. You might need to run the container without Portainer in this case. More information on [this issue](https://github.com/qdm12/gluetun/issues/139).
