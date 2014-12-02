## 1. Create new SSH Key

_For best results, don't use a passphrase._
```
cd ~/.ssh
ssh-keygen KEY_NAME
ssh-add KEY_NAME
```

## 2. Create DigitalOcean account
1. [Sign up](https://cloud.digitalocean.com/registrations/new)
2. Add account detail to Bitium
3. Assign co-workers to Bitium application

## 3. [Create Droplet](https://www.digitalocean.com/community/tutorials/how-to-use-the-dokku-one-click-install-image-to-deploy-your-app)
1. Add Droplet name
2. Select region
3. Enable backups
4. Select the Dokku on Ubuntu 14.04 application
5. Add SSH Key (`pbcopy < ~/.ssh/KEY_NAME.pub`)
6. Create Droplet
8. Visit the Droplet's IP in a web browser to finish setup 

## 4. Setup Droplet
 1. Set hostname to match the domain (example.com.au)
 2. **Enable 'Use virtualhost naming for apps'**

## 5. Configure Dokku
1. SSH into new Droplet (`ssh root@IP_ADDRESS`)
2. Add server to know hosts (`yes`)
3. Install [MariaDB plugin](https://github.com/Kloadut/dokku-md-plugin)
4. Install [Domains plugin](https://github.com/wmluke/dokku-domains-plugin)
5. Install [MariaDB](https://downloads.mariadb.org/mariadb/repositories/#mirror=aarnet_pty_ltd&distro=Ubuntu&distro_release=trusty&version=5.5) (Ubuntu 14.04 Trusty, MariaDB  5.5)

## 6. [Setup Swapfile](https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04#the-faster-way)

```
sudo fallocate -l 4G /swapfile & Verify:  ls -lh /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo swapon -s
sudo echo '/swapfile   none    swap    sw    0   0' >> /etc/fstab
sudo sysctl vm.swappiness=10
sudo echo 'vm.swappiness=10' >> /etc/sysctl.conf
sudo sysctl vm.vfs_cache_pressure=50
sudo echo 'vm.vfs_cache_pressure = 50' >> /etc/sysctl.conf
```

## 7. Install latest Buildstep

```
git clone https://github.com/progrium/buildstep.git
cd buildstep
make build
```

## 8. Install latest stable Docker

```
apt-get update
apt-get upgrade docker.io
service docker start
```

## 9. Deploy

```
gulp build --env production
git add --all
git commit -m "Initial"
gulp deploy-init
gulp db-push
gulp deploy
```