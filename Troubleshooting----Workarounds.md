# 1. Synapse (Matrix) nginx delegation example for Zoraxy

```
server {
    listen 8200;
    listen [::]:8200;
    server_name MATRIX.YOUR.DOMAIN;

     location /.well-known/matrix/server {
        add_header Access-Control-Allow-Origin '*';
        return 200 '{ "m.server": "MATRIX.YOUR.DOMAIN:443" }';
    }

    location /.well-known/matrix/client {
        # If your sever_name here doesn't match your matrix homeserver URL
        # (e.g. hostname.com as server_name and matrix.hostname.com as homeserver URL)
        add_header Access-Control-Allow-Origin '*';
        return 200 '{ "m.homeserver": { "base_url": "https://MATRIX.YOUR.DOMAIN" } }';
    }

    location /_matrix {
        proxy_pass http://172.40.0.50:8008;
    }
}
```

# 2. Fixing Wordpress "Mixed content" or "CSP header" errors

Apache needs to be informed, that HTTPS is already server by another proxy, Zoraxy in our case.

Now your site can look like this:

![wp1](https://github.com/tobychui/zoraxy/assets/110860055/09900779-0845-4c00-8fe7-5451f7775176)
Adminpanel


We need to edit the wp-config.php file as root user. 
Switch to root user:

`sudo su`

The file is located at the Wordpress-webroot (/var/www/html/wordpress). 

`cd /var/www/html/wordpress`

Sidenote:

If you use Wordpress in Docker and you used the standard docker-compose example the file should located at /var/lib/docker/volumes/wordpress_wordpress/_data/wp-config.php

Open the wp-config.php with editor as root

`nano wp-config.php`

Put in these lines after the "<?php" part of the file

`if ( (!empty( $_SERVER['HTTP_X_FORWARDED_HOST'])) || (!empty( $_SERVER['HTTP_X_FORWARDED_FOR'])) ) { $_SERVER['HTTPS'] = 'on'; }`


![addedlines](https://github.com/tobychui/zoraxy/assets/110860055/b38051de-a61a-4d29-aa7e-78c1c47b8652)


Save the file with **CTRL + O** and leave nano with **CTRL + X**

Now we need to edit the vHost for apache:

`nano /etc/apache2/sites-available/wordpress.conf`

Add this under `ServerName`

```
     Protocols h2 h2c http/1.1
     RemoteIPHeader X-Forwarded-For
     SetEnvIf X-Forwarded-Proto "^https$" HTTPS=on
```

Save the file with **CTRL + O** and leave nano with **CTRL + X**

Restart apache with `sudo systemctl restart apache2` and reload your page!

![finished](https://github.com/tobychui/zoraxy/assets/110860055/8d433ac8-a5ff-4638-a105-e59f4b2151a1)
Adminpanel

You can now leave the root shell with

`exit`


Tested with Wordpress and Apache on a hostinstallation and Wordpress in Docker (wordpress:latest) with existing sites.

# 3. Install Go on your host (Debian 11 / Ubuntu 22.04)

Installing Go is required to build Zoraxy. The packages in the Ubuntu and Debian repositories provide an outdated version (v1.18 for Ubuntu 22.04 and v1.15 for Debian Bullseye), but Zoraxy needs v1.20.

For Ubuntu, you can use the snap package, which is easily installed with:

`sudo snap install go --classic`

On Debian we need a few more steps, but it is not this hard:

1. Copy Go to your host:

   `wget https://go.dev/dl/go1.20.4.linux-amd64.tar.gz`

2. Extract the archive and copy it to the right place:

   `sudo tar -C /usr/local -xzf go1.20.4.linux-amd64.tar.gz`

3. Add Go to PATH:

   `echo "export PATH=/usr/local/go/bin:${PATH}" | sudo tee -a $HOME/.profile`

4. Normally you would need to logout and login again, or you run this to apply:

   `source $HOME/.profile`

5. Check Go version with:

   `go version`

![go](https://github.com/tobychui/zoraxy/assets/110860055/88a35607-8c98-438d-b75f-e08018ab913a)

Successfully installed Go

# 4. If you are now having problems generating ACME certificates while using Zoraxy

When you get the following error, you will not be able to renew the SSL certificate, you will only be able to upload the certificate manually, and when you add a new proxy rule, the certificate will not be created. So, if your case is like what I predicted, please follow the following method. You won't need to reinstall zoraxy or anything.

Error:
`Error: one or more domains had a problem: [sub-domain.domain.net] acme: error: 403 :: urn:ietf:params:acme:error:unauthorized :: 2606:4700:3035::ac43:9b40: Invalid response from https://sub-domain.domain.net/.well-known/acme-challenge/TkzCltSxBm5sYYU1HqaYa6_T5MSmDM50gVuOLgBM1eY: 525`

How to solve:
1. Open `ACME Tool`
2. Fill field `Domain(s)` is `domain.xx, *.domain.xx` (you must change your domain)
3. Edit DNS Challange depending on your provider
4. Done `Get Certificate`.

Now, let 's check if the error has been fixed successfully. The reason why this problem happens. Simply this is a bug from Zoraxy when integrating ACME, like your primary certificate has a problem that makes all other certificates not have a root certificate to rely on and makes ACME unable to resolve domain names.