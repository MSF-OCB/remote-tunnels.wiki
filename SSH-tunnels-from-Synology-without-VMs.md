A service needs to be created, one per tunnel, in `/etc/init/`,
the service will then download the script to start a tunnel from GitHub using cURL and execute it:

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
      bash -s -- 7109 sshrelay2.ocb.msf.org /root/id_tunnel &
end script

post-stop script
    echo stopped tunnel
end script
```

You can start/stop/get status of such a service, by typing e.g.
```bash
$ sudo initctl status autossh-tunnel-sshrelay1
```
