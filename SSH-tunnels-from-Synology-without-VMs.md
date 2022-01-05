A service needs to be created, one per relay, in `/etc/init/`,
the service will then download the script to start a tunnel from GitHub using cURL and execute it.

In the code below, you should:
1. Replace `XXXX` by the port defined for this Nestor instance in json/tunnels.d/synology-tunnels.json
1. Replace the domain name for the relay, we should have 3 services, each having one of these relay domains:
   1. sshrelay1.ocb.msf.org
   1. sshrelay2.ocb.msf.org
   1. sshrelay-za-1.ocb.msf.org

It is important that we always have a service **for every relay**, since otherwise you will experience issues
with our DNS load-balancing.

```bash
description "start tunnel on sshrelay2"

author "MSF OCB"
start on syno.volume.ready
stop on runlevel [06]

nice 0

respawn
respawn limit 5 10

pre-start script
    echo starting tunnel
end script

script
    exec curl -L https://github.com/MSF-OCB/remote-tunnels/raw/master/synology/start-autossh-tunnel.sh | \
      bash -s -- XXXX sshrelay2.ocb.msf.org /root/id_tunnel &
end script

post-stop script
    echo stopped tunnel
end script
```

You can start/stop/get status of such a service, by typing e.g.
```bash
$ sudo initctl status autossh-tunnel-sshrelay1
```
