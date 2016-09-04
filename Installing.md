# Installing Pterodactyl Daemon

### OVH Customers
Please be aware that OVH installs a modified kernel that does not support important docker features. If you use OVH check your kernel version by running `uname -r`. If your kernel ends in `-xxxx-grs-ipv6-64` you're probably using a non-supported kernel. Please see [[Updating Your OVH Kernel]] for how to fix that.

First we need to install some extra kernel utilities.
```
ptdl@host:~# apt-get install linux-image-extra-$(uname -r)
```

Then we need to install Docker and NodeJS 5.
```
ptdl@host:~# curl -sSL https://get.docker.com/ | sh
ptdl@host:~# curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
ptdl@host:~# apt-get install nodejs
```

Make our default folders for storing the daemon and associated SFTP data.
```
ptdl@host:~# mkdir -p /srv/daemon /srv/daemon-data
```

Install the raw daemon files.
```
ptdl@host:~# cd /srv/daemon
ptdl@host:~# curl -L https://github.com/Pterodactyl/Daemon/archive/v0.1.2-beta.tar.gz > v0.1.2-beta.tar.gz
ptdl@host:~# tar --strip-components=1 -xzvf v0.1.2-beta.tar.gz
```

Install the daemon (this could take a few minutes).
```
ptdl@host:~# npm install --production
```

Create the SFTP docker container.
```
ptdl@host:~# docker run -d --name ptdl-sftp -p 2022:22 -v /srv/daemon-data:/sftp-root -v /srv/daemon/config/credentials:/creds quay.io/pterodactyl/scrappy
```

We now need to add the node on the panel. Once that is done you should be shown a configuration file page, copy the contents of the box into the `core.json` file.
```
ptdl@host:~# nano config/core.json
```

Start the Daemon (requires root permissions right now).
```
ptdl@host:~# npm start
```

## Daemonizing

To run as a daemon (ensure it runs without errors before doing this):
```
ptdl@host:~# npm install -g forever
ptdl@host:~# forever start src/index.js
```

## Viewing logs when running as Daemon
```
ptdl@host:~# tail -f logs/info.log -f logs/error.log | node_modules/bunyan/bin/bunyan -o short
```