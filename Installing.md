```
apt-get install linux-image-extra-$(uname -r)
curl -sSL https://get.docker.com/ | sh
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
apt-get install nodejs
mkdir -p /srv/daemon /srv/daemon-data
cd /srv/daemon
curl -L https://github.com/Pterodactyl/Daemon/archive/v0.1.1-beta.tar.gz > v0.1.1-beta.tar.gz
tar --strip-components=1 -xzvf v0.1.1-beta.tar.gz
npm install --production
docker run -d --name ptdl-sftp -p 2022:22 -v /srv/daemon-data:/sftp-root -v /srv/daemon/config/credentials:/creds quay.io/pterodactyl/scrappy
nano config/core.json
npm start
```

To run as a daemon (ensure it runs without errors before doing this):
```
npm install -g forever
forever start src/index.js
```

```
tail -f logs/info.log -f logs/error.log | node_modules/bunyan/bin/bunyan -o short
```