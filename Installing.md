```
apt-get install linux-image-extra-$(uname -r)
curl -sSL https://get.docker.com/ | sh
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
apt-get install nodejs
mkdir -p /srv/daemon /srv/daemon-data
cd /srv/daemon
curl -L https://github.com/Pterodactyl/Daemon/archive/v0.0.1-beta.tar.gz > daemon.tar.gz
tar --strip-components=1 -xzvf daemon.tar.gz
npm install --production
docker run -d --name sftp -p 2022:22 -v /srv/daemon-data:/sftp-root -v /srv/daemon/config/credentials:/creds quay.io/pterodactyl/scrappy
nano config/core.json
npm start
```

```
npm install -g forever
forever start src/index.js
```

```
tail -f logs/info.log -f /logs/error.log | node_modules/bunyan/bin/bunyan -o short
```