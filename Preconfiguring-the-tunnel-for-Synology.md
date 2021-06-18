- Install SynoCli Network Tools from: https://synocommunity.com/package/synocli-net
	To have ssh tools and autossh
- Enable ssh service on Nestor from control panel >> snmp and terminal 
- Access Nestor using Git Bash `ssh admin@nestor_IP`

Generate an ed25519 SSH Key and go to directory `/var/services/homes/admin/.ssh`:
```bash
  admin@nestor:~ $ ssh-keygen -t ed25519 -C "admin@nestor"
```

copy the public file to `NixOS-OCB-config:json/tunnels.json`

and add the host name, and the port.
as root we create the 4 files:
/etc/init/autossh-tunnel-sshrelay1.conf 
/etc/init/autossh-tunnel-sshrelay2.conf
/etc/init/autossh-tunnel-sshrelay-za-1.conf
/etc/init/start_zabbix_tunnel.conf
