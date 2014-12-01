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
  1. Add Droplet Name
  2. Select Region
  3. Enable Backups (only)
  4. Application - Dokku on 14.04
  5. Add SSH Key (.pub file content)
  6. Create Droplet
  7. Wait 55 seconds
  8. Go to droplet IP  

4. Setup Droplet
 1. Go to droplet IP
 2. Set hostname to match the domain url (example.com.au)
 3. enable 'Use virtualhost naming for apps' <--- Important
 4. Finish Setup

5. Configure Dokku
 1. ssh into new server (ssh root@ip.ad.re.ss)
 2. add server to know hosts (yes)
 3. install mariadb plugin (https://github.com/Kloadut/dokku-md-plugin)
 4. install domains plugin (https://github.com/wmluke/dokku-domains-plugin)
 5. install mariadb (Ubuntu, 14.04 trusty, 5.5)(https://downloads.mariadb.org/mariadb/repositories/#mirror=aarnet_pty_ltd&distro=Ubuntu&distro_release=trusty&version=5.5)

6. Setup Swapfile: https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04#the-faster-way
 1. From the Root:  sudo fallocate -l 4G /swapfile & Verify:  ls -lh /swapfile
 2. sudo chmod 600 /swapfile
 3. sudo mkswap /swapfile
 4. sudo swapon /swapfile
 5. sudo swapon -s
 6. free -m
 7. sudo nano /etc/fstab
 7.1 add "/swapfile   none    swap    sw    0   0" to the bottom of the file and save
 8. sudo sysctl vm.swappiness=10
 9. sudo nano /etc/sysctl.conf
 10. add "vm.swappiness=10" to bottom of file and save
 11. sudo sysctl vm.vfs_cache_pressure=50
 12. sudo nano /etc/sysctl.conf
 13. add "vm.vfs_cache_pressure = 50" to bottom of file and save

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
