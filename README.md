# domain-allowlist 1.2.0

This package pins a configured list of hostnames to one IPv4 snapshot and uses
that exact snapshot for both:

1. `iptables` forwarding allow rules from `br0`, and
2. NetworkManager shared-mode `dnsmasq` answers.

A fresh snapshot is created on every boot. If the system stays up, a new
snapshot is attempted every 24 hours. A failed refresh never destroys the last
working snapshot.

## Build

```sh
dpkg-deb --root-owner-group --build domain-allowlist domain-allowlist_1.2.0_all.deb
```

## Install

```sh
sudo apt install ./domain-allowlist_1.2.0_all.deb
sudo reboot
```

## Configure

Edit:

```text
/etc/domain-allowlist.conf
```

Then reboot or restart the service if only the domain list/timing values changed.
For the first installation or changes to the dnsmasq shared config, restart the
NetworkManager shared `br0` connection or reboot so dnsmasq reads the config.

## Runtime files

- `/run/domain-allowlist/snapshot.hosts`
- `/run/domain-allowlist/last_refresh_uptime`
- `/run/dnsmasq/domain-allowlist.hosts`

## Diagnostics

```sh
sudo systemctl status domain-allowlist
sudo journalctl -u domain-allowlist -f
sudo iptables -L DOMAIN_ALLOW -n -v --line-numbers
sudo iptables -L nm-sh-fw-br0 -n -v --line-numbers
cat /run/dnsmasq/domain-allowlist.hosts
```
