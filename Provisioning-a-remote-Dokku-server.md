# Instructions for provision remote Dokku servers

1. **Create new SSH Key**
  1. cd ~/.ssh
  2. Generate new key (ssh-keygen: client_environemnt,  no passphrase)
  3. ssh-add new key

2. **Create Account**
  1. Add account detail to bitium
  2. Assign co-workers to bitium application

3. **Create Droplet**  
_https://www.digitalocean.com/community/tutorials/how-to-use-the-dokku-one-click-install-image-to-deploy-your-app_
-3.1 Add Droplet Name
-3.2 Select Region
-3.3 Enable Backups (only)
-3.4 Application - Dokku on 14.04
-3.5 Add SSH Key (.pub file content)
-3.6 Create Droplet
-3.7 Wait 55 seconds
-3.8 Go to droplet IP 

4. Setup Droplet
-4.1 Go to droplet IP
-4.2 Set hostname to match the domain url (example.com.au)
-4.3 enable 'Use virtualhost naming for apps' <--- Important
-4.4 Finish Setup

5. Configure Dokku
-5.1 ssh into new server (ssh root@ip.ad.re.ss)
-5.2 add server to know hosts (yes)
-5.3 install mariadb plugin (https://github.com/Kloadut/dokku-md-plugin)
-5.4 install domains plugin (https://github.com/wmluke/dokku-domains-plugin)
-5.5 install mariadb (Ubuntu, 14.04 trusty, 5.5)(https://downloads.mariadb.org/mariadb/repositories/#mirror=aarnet_pty_ltd&distro=Ubuntu&distro_release=trusty&version=5.5)

6. Setup Swapfile: https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04#the-faster-way
-6.1 From the Root:  sudo fallocate -l 4G /swapfile & Verify:  ls -lh /swapfile
-6.2 sudo chmod 600 /swapfile
-6.3 sudo mkswap /swapfile
-6.4 sudo swapon /swapfile
-6.5 sudo swapon -s
-6.6 free -m
-6.7 sudo nano /etc/fstab
-6.7.1 add "/swapfile   none    swap    sw    0   0" to the bottom of the file and save
-6.8 sudo sysctl vm.swappiness=10
-6.9 sudo nano /etc/sysctl.conf
-6.10 add "vm.swappiness=10" to bottom of file and save
-6.11 sudo sysctl vm.vfs_cache_pressure=50
-6.12 sudo nano /etc/sysctl.conf
-6.13 add "vm.vfs_cache_pressure = 50" to bottom of file and save

7. Setup buildsetep
-7.1 cd home/buildstep
-7.2 git pull
-7.3 make build

8. Deploy
-8.1 gulp build --env production
-8.2 git commit 
-8.3 gulp deploy-init
-8.4 ssh into new server (ssh root@ip.ad.re.ss)
-8.5 dokku mariadb:create {slug}
-8.4 gulp db-push
