This is a wiki page for website maintenance.

### Server

### Domain

### SSL Certification
#### Redirect Request to SSL
[This article](https://wiki.apache.org/httpd/RedirectSSL) has a good instruction on how to redirect http request to SSL.

On our server, the file at `/etc/apache2/sites-enabled/000-default` contains VirtualHost for http connect. So the command `Redirect permanent / https://satroad.com` is added in this file.
