```
sudo npm i am-nginx-vhost -g
sudo vhost init
```

Edit `nano ~/.am-nginx-vhost.env`
```
LETSENCRYPT_BIN=certbot
LETSENCRYPT_EMAIL=anton@mokr.org
```

```
# https://certbot.eff.org/#ubuntuxenial-other
sudo apt-get update \
&& sudo apt-get install -y software-properties-common \
&& sudo add-apt-repository ppa:certbot/certbot \
&& sudo apt-get update \
&& sudo apt-get install -y certbot

sudo vhost add -h ns392890.ip-176-31-104.eu -p 5000
```

Log

```
"ns100.ovh.net" DNS support is not implemented
nginx vhost ns392890.ip-176-31-104.eu config written to /etc/nginx/sites-available/ns392890.ip-176-31-104.eu
nginx vhost ns392890.ip-176-31-104.eu enabled /etc/nginx/sites-enabled/ns392890.ip-176-31-104.eu
nginx test: ok
nginx reload: ok
letsencrypt ensure dir /var/www/letsencrypt
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Obtaining a new certificate
Performing the following challenges:
http-01 challenge for ns392890.ip-176-31-104.eu
Using the webroot path /var/www/letsencrypt for all unmatched domains.
Waiting for verification...
Cleaning up challenges
IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/ns392890.ip-176-31-104.eu/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/ns392890.ip-176-31-104.eu/privkey.pem
   Your cert will expire on 2017-12-09. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot
   again. To non-interactively renew *all* of your certificates, run
   "certbot renew"
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le

letsencrypt ns392890.ip-176-31-104.eu certificate created
nginx vhost ns392890.ip-176-31-104.eu config written to /etc/nginx/sites-available/ns392890.ip-176-31-104.eu
nginx test: ok
nginx reload: ok
```