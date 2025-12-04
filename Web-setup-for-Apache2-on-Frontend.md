# This has the needed definition and installation for the frontend.

Run Ansible playbook
`ansible-playbook --vault-password-file=.passcode -i ./inventory/inventory.yml ./playbooks/Install_frontend.yml `


### Default Apache2 starting sites-available:
```
<VirtualHost *:80>
    ServerName frontend.peerapp.eu
    DocumentRoot /var/www/html

    <Directory /var/www/html>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```


### Final Apache2 sites-available  
```
<VirtualHost *:443>
    ServerName frontend.peerapp.eu
    DocumentRoot /var/www/html

    SSLEngine on
    SSLProtocol all -SSLv2 -SSLv3
    SSLCipherSuite HIGH:!aNULL:!MD5
    SSLCertificateFile /etc/letsencrypt/live/frontend.peerapp.eu/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/frontend.peerapp.eu/privkey.pem

    <FilesMatch "\.(cgi|shtml|phtml|php)$">
        SSLOptions +StdEnvVars
    </FilesMatch>

    <Directory /usr/lib/cgi-bin>
        SSLOptions +StdEnvVars
        AllowOverride All
        Require all granted
    </Directory>
    <Directory /var/www/html>
    	AllowOverride All
    	Require all granted
    </Directory>
</VirtualHost>

<VirtualHost *:80>
    ServerName frontend.peerapp.eu
    
    # Redirect all HTTP requests to HTTPS domain
    Redirect permanent / https://frontend.peerapp.eu/
</VirtualHost>
```

## Certbot definitions
`sudo certbot --apache -v -d frontend.peerapp.eu`


## Apache link to new file. 
`sudo ln -s /etc/apache2/sites-available/frontend_peerapp.conf /etc/apache2/sites-enabled/000-default.conf`

## Networking ymal netplan 50
`sudo nano /etc/netplan/50-cloud-init.yaml`
```
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.1.120/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```



