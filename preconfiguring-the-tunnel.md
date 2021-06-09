-	Install SynoCli Network Tools from:
https://synocommunity.com/package/synocli-net

	To have ssh tools and autossh 

-	Enable ssh service on Nestor from control panel >> snmp and terminal 


-	Access Nestor using Git Bash or putty 
ssh admin@nestor_IP

Generate ed25519 SSH Key
Go to directory 
/var/services/homes/admin/.ssh
admin@nestor:~ $ ssh-keygen -t ed25519 -C " admin@nestor "

copy the public file to NixOS-OCB-config/json/tunnels.json

and file the host name , public key and the port
