
### ufw

create app config `/etc/ufw/applications.d/ipsec-vpn-server`

```ini
[IPsec VPN Server]
title=IPsec VPN Server
description=IPsec VPN Server
ports=500,4500/udp
```

```bash
ufw app update ipsec-vpn-server
ufw allow "IPsec VPN Server"
```