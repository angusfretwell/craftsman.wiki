Instructions for provision remote Dokku servers will live here.

1.Create new SSH Key 
-1.1 cd ~/.ssh
-1.2 Generate new key (ssh-keygen: client_environemnt,  no passphrase)
-1.3 ssh-add new key

2.Create account
-2.1 Add account detail to bitium
-2.3 Assign co-workers to bitium application

3.Create Droplet - https://www.digitalocean.com/community/tutorials/how-to-use-the-dokku-one-click-install-image-to-deploy-your-app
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

6. Setup Swapfile




