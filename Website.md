This is a wiki page for website maintenance.

### Structure
![Our Software and Hardware Diagram](./img/Server_Structure.png)

---

### Server

---
### Domain
Our first domain is [www.SATRoad.com](https://www.SATRoad.com)! Congratulations!

> Koo is the billing contact of the domain, and I am the technical contact. The domain will expire in one year and I didn't choose auto-renew.

Now we can have access to our ownCloud server by typing [www.satroad.com/owncloud](https://www.satroad.com/owncloud) In ownCloud's config I added the domain as a trusted domain.

Our second domain is [www.SATClouds.com](http://www.SATClouds.com). This domain is used to separate direct accessible contents with sensitive contents. Public files and images will be deployed under this domain and its subdomains, in combination with Aliyun's OSS and CDN servers.

#### Subdomain Forward
Current the subdomain `wiki.satroad.com` is forwarded to our [GitHub Wiki Page](https://github.com/SATRoad/database/wiki). The redirect type is 301 (Permanent), and we forward it with masking. Masking will not work for https, so it's a subdomain forward only. Guides for all the steps are [here](https://support.godaddy.com/help/article/422/manually-forwarding-or-masking-your-domain-name?prog_id=GoDaddy#add).

Now we can have access to our wiki site by typing [wiki.satroad.com](http://wiki.satroad.com).

We still hope to deploy the site on our own server, but maybe not now :<

#### SSL Certificate
##### Key and Cert
The SSL certificate we use is a [one-year free certification](https://www.startssl.com/?app=1) from **StartSSL**. Before getting issued a certificate, we need to creat a certificate signing request from our web host(Linode or other VPS). Detailed instructions can be found here: [Obtaining a Commercial SSL Certificate](https://www.linode.com/docs/websites/ssl/obtaining-a-commercial-ssl-certificate).

##### Install SSL Certificates
Guides on how to install the certificate is available here: [SSL Certificates with Apache 2 on Ubuntu](https://www.linode.com/docs/websites/ssl/ssl-certificates-with-apache-2-on-ubuntu)

However, this guide includes parameter that newbies don't understand. Here is an official configure file of ownCloud which can be used as a good example: [ownCloud Manual Installation](https://doc.owncloud.org/server/6.0/admin_manual/installation/installation_source.html).

##### Redirect Request to SSL
[This article](https://wiki.apache.org/httpd/RedirectSSL) has a good instruction on how to redirect http request to SSL.

On our server, the file at `/etc/apache2/sites-enabled/000-default` contains VirtualHost for http connect. So the command `Redirect permanent / https://satroad.com` is added in this file.

##### Decrypt Private Key
[This article](https://major.io/2007/03/23/exporting-ssl-certificates-from-windows-to-linux/) has information on how to decrypt private key, thus avoid typing password for the key each time apache is restarted.

##### Lack of Support on Android


---
### SQL
#### phpMyAdmin
[phpMyAdmin](http://www.phpmyadmin.net/home_page/index.php) is installed on our VPS. Because Debian has the package in its package repositories, the installation is quite easy.

A auto-config script follows the installation which requires you to provide username and password for administartor account in your MySQL because the script uses it to add an user and database for phpMyAdmin. However, the script also uses the password as the default password for the new user "phpMyAdmin" and stored it in its configuration file (`\etc\phpmyadmin\config-db.php` in our case), it's quite dangerous. So I edited the file and changed the password (please be aware that you also need to change the password of the user "phpMyAdmin" in your MySQL to meet the edit). The new password itself is not of great importance because the related accout "phpmyadmin" has no privileges on any database except all privileges of database "phpmyadmin" which is used for the package only.

Visit [https://satroad.com/phpmyadmin](https://satroad.com/phpmyadmin) and log in using one of the MySQL accounts, now it's much easier to visit our database.

I also added a user `playground` with the same password for test and play. It has all privileges on database `playground` and can only access from `localhost` (which means you need phpMyAdmin to use the account) and has limits listed below:
```
->     WITH MAX_QUERIES_PER_HOUR 100
->          MAX_UPDATES_PER_HOUR 100
->          MAX_CONNECTIONS_PER_HOUR 20
->          MAX_USER_CONNECTIONS 2;
```

---
### Email
Currently we use email system provided by www.net.cn for our `@satroad.com` domain mail. To achieve this, [DNS zone file was changed](http://help.www.net.cn/knowledge_detail.htm?spm=5334.7473463.b1.10.ouQ48m&&knowledgeId=5867860&categoryId=8311105).

CNAME for `mail` is **DISABLED** for security reason as we don't have a wildcard SSL certificate for sub-domains. Currently web login is only available through `qiye.aliyun.com`, which has complete SSL support. Username is your complete email address including `@satroad.com`.

> [A guide on how to add accounts.](http://help.www.net.cn/knowledge_detail.htm?spm=5334.7473463.b2.1.Hl0V4e&categoryId=8311147&knowledgeId=5867623)
>
> Mail Address List:
> + `admin@satroad.com`
> + `postmaster@satroad.com`
> + `info@satroad.com`
> + `support@satroad.com`
>
> All these mail addresses are currently forwarded to administrator's personal mail address with gmail's filters adding tags automatically. So spam filter level in these accounts should be turned off as gmail can already handle it.
> We can also use our own client to send mails as "yourname@satroad.com"  
>> (SMTP Server Address: `smtp.satroad.com`, Port Number 465, Authentication Type: SSL)
> CNAME in DNS Zone File for smtp is already added. So is it for the POP3 server `pop3.satroad.com` and IMAP server `imap.satroad.com`

Now our VPS can use `mail` command to send mail through our Aliyun smtp server. The package we use is [`SSMTP`](https://wiki.archlinux.org/index.php/SSMTP). The port used is port 25 with SSL/TLS disabled. Aliyun's smtp server doesn't support TLS and port 587, and `ssmpt` doesn't support SSL(?), that's why we use port 25 instead of 465 or 587.

---
### Cloud Drive
#### ownCloud Installation
ownCloud 8.0.0 is installed.
> + Directory permissions are set according to this guide: [Setting Strong Directory Permissions](https://doc.owncloud.org/server/7.0/admin_manual/installation/installation_wizard.html#setting-strong-directory-permissions).
> + The default charset of apache2 should also be set to UTF-8, informations are [here](https://forum.owncloud.org/viewtopic.php?t=26289&p=78985).
>
> For ownCloud 8.0.0 there is a bug on recognization of default PHP charset. Informations are [here](https://forum.owncloud.org/viewtopic.php?t=26289&p=78985).
If you set your default charset in `php.ini` to `utf-8` instead of `UTF-8`, ownCloud failed to recognize the lower case "utf-8" and kept warning you. One solution is to change default charset setting in PHP from "utf-8" to "UTF-8", the other one is to wait for a fix in newer version ([ownCloud team is already on their way](https://github.com/owncloud/core/pull/14097)).

#### ownCloud Upgrade and Update
[Upgrading Your ownCloud Server](https://doc.owncloud.org/server/8.0/admin_manual/maintenance/upgrade.html)  
[Updating ownCloud with the Updater App](https://doc.owncloud.org/server/8.0/admin_manual/maintenance/update.html)

> Please be aware that if you set strong directory permissions, you may need to [change some permissions](https://doc.owncloud.org/server/8.0/admin_manual/maintenance/update.html#setting-strong-permissions) for update (upgrade not included).

##### Auto Update of ownCloud
> **NEVER TESTED YET**

It is just like what's listed in [Updating ownCloud with the Updater App](https://doc.owncloud.org/server/8.0/admin_manual/maintenance/update.html).

0. Backup ownCloud. Check [this](https://doc.owncloud.org/server/8.0/admin_manual/maintenance/backup.html)

1. First, change owner of ownCloud folder.(Check [this](https://doc.owncloud.org/server/8.0/admin_manual/maintenance/update.html#setting-strong-permissions)).
``` bash
  chown -R www-data:www-data /var/www/owncloud
```

2. Update using occ command. Check [this article](https://doc.owncloud.org/server/8.0/admin_manual/maintenance/update.html)'s step 7 and its note. The command is listed below.
``` bash
  sudo -u www-data php occ upgrade
```

3. Set strong dictionary permission back using the script below.
``` bash
  #!/bin/bash
  ocpath='/var/www/owncloud'
  htuser='www-data'

  find ${ocpath}/ -type f -print0 | xargs -0 chmod 0640
  find ${ocpath}/ -type d -print0 | xargs -0 chmod 0750

  chown -R root:${htuser} ${ocpath}/
  chown -R ${htuser}:${htuser} ${ocpath}/apps/
  chown -R ${htuser}:${htuser} ${ocpath}/config/
  chown -R ${htuser}:${htuser} ${ocpath}/data/

  chown root:${htuser} ${ocpath}/.htaccess
  chown root:${htuser} ${ocpath}/data/.htaccess

  chmod 0644 ${ocpath}/.htaccess
  chmod 0644 ${ocpath}/data/.htaccess
```

4. All set.

---
### Message
