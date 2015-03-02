This is a wiki page for website maintenance.

### Server

---
### Domain
Our first domain is `www.SATRoad.com`! Congratulations!

> Koo is the billing contact of the domain, and I am the technical contact. The domain will expire in one year and I didn't choose auto-renew.

Now we can have access to our ownCloud server by typing [www.satroad.com/owncloud](www.satroad.com/owncloud)

In ownCloud's config I added the domain as a trusted domain.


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

---
### Email

---
### Cloud Drive

---
### Message
