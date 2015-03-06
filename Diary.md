# Feb. 2015
## 26th
Checked the domain status. Now we decide to start with SATRoad.com. I tried to register it at GoDaddy.com using its 99 cents promo code "99word" but failed because of my Chinese credit card. I will contact koo for help on payment tomorrow.

## 27th
Listed necessary practice books we may need for our database on [a Trello card](https://trello.com/c/WRh7zVbG). By the way, if we want the look of our front-end somehow like the test book, we should have a look at the layout of real test questions in the official guide book (an online preview is available on [Google Books](https://books.google.co.jp/books?id=q1MhmBn0GRgC&lpg=PP1&dq=The%20Official%20SAT%20Subject%20Tests%20in%20Mathematics%20Levels&pg=PA122#v=onepage&q&f=false), what we need to see first starts from page 120).

I also adjusted the work flow I use on our GitHub wiki. Currently I decide to clone the wiki itself to my desktop PC and edit `.md` files using [Atom](https://atom.io/), and commit all the changes using [GitHub for Windows](https://windows.github.com/). I also tried MarkdownPad2, and uninstalled after few minutes, not because it's not good, but because it has limits for free users on some necessary features such as markdown-table support and autosave. Atom also has some drawbacks on soft wrap of Chinese, so I decide to change our diary to English.

Hope I can one day integrate Atom with GitHub, as both are from GitHub Inc., I believe it won't take long -- maybe there are already lot of ways and I just missed them.

### First domain
Our first domain is `www.SATRoad.com`! Congratulations!

Now we can have access to our ownCloud server by typing [www.satroad.com/owncloud](https://www.satroad.com/owncloud)

In ownCloud's config I added the domain as a trusted domain.

Now we need an SSL certification for our domain. Currently [StartSSL](https://www.startssl.com/?app=1)'s free one-year certification is not available, so we may need to try alternative ones -- most of them are paid ones.

I also get in touch with a senior student from our university who has interests on our work.

## 28th
### SSL Certificate
Today is the last day of the month, I managed to install the SSH certificate on our site. Now we can visit [**our SECURED homepage**](https://www.satroad.com). HTTP request will also be redirected to SSL pages. Further details can be found on **Website** wiki page.

I also find a scan of CollegeBoard's official guide which includes sample test. We can further discuss the layout and try to follow it in our future design.

Stackshare.io is a nice place to explore possible dev tools for our website.

I have sketched a possible view of the web page, It will be uploaded tomorrow.

---
# March

## 1st
I placed order on two necessary reference books for our students on Amazon US. They will receive it in nearly half a month. One of the books is [*320 SAT Math Subject Test Problems arranged by Topic and Difficulty Level - Level 2*](http://www.amazon.com/Subject-Problems-arranged-Topic-Difficulty/dp/1499396678/ref=pd_bxgy_b_text_y) by Steve Warner. The way he sorts these questions by difficulties and topics is great and inspiring.


## 2nd
### New ownCloud Server
Our ownCloud server is uploaded to 8.0.0, I am still exploring the new features. Directory permissions are set according to this guide: [Setting Strong Directory Permissions](https://doc.owncloud.org/server/7.0/admin_manual/installation/installation_wizard.html#setting-strong-directory-permissions).

For ownCloud 8.0.0 there is a bug on recognization of default PHP charset. Informations are [here](https://forum.owncloud.org/viewtopic.php?t=26289&p=78985).
If you set your default charset in `php.ini` to `utf-8` instead of `UTF-8`, ownCloud failed to recognize the lower case "utf-8" and kept warning you. One solution is to change default charset setting in PHP from "utf-8" to "UTF-8", the other one is to wait for a fix in newer version ([ownCloud team is already on their way](https://github.com/owncloud/core/pull/14097)).


### phpMyAdmin
I also installed [phpMyAdmin](http://www.phpmyadmin.net/home_page/index.php) on our VPS today. Because Debian has the package in its package repositories, the installation is quite easy.

A auto-config script follows the installation which requires you to provide username and password for administartor account in your MySQL because the script uses it to add an user and database for phpMyAdmin. However, the script also uses the password as the default password for the new user "phpMyAdmin" and stored it in its configuration file (`\etc\phpmyadmin\config-db.php` in our case), it's quite dangerous. So I edited the file and changed the password (please be aware that you also need to change the password of the user "phpMyAdmin" in your MySQL to meet the edit). The new password itself is not of great importance because the related accout "phpmyadmin" has no privileges on any database except all privileges of database "phpmyadmin" which is used for the package only.

### Email Server
We now begin to use email system provided by Aliyun for our domain mail. Now we have `@satroad.com` mail addresses!

[DNS zone file was changed](http://help.www.net.cn/knowledge_detail.htm?spm=5334.7473463.b1.10.ouQ48m&&knowledgeId=5867860&categoryId=8311105) to use our domain for our mail address.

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

## 3rd
### hostname
Our first server's [hostname is changed](http://www.cyberciti.biz/faq/debian-change-hostname-permanently/) to SATRoad.Linode.0x0001 in `/etc/hostname`, `/etc/hosts` also added the line below
```
127.0.0.1       SATRoad.Linode.0x0001 SATR0001
```
Email from ownCloud can now be sent through smtp.satroad.com so our account can get notifications by email.


## 4th
URL Format and Behavior of GitHub Markdown is tested.

### Test Markdown Support for Link: `[Text](URL)`

For `[Text](./newpath)`, The HTML output is `<a href="./newpath">Text</a>` and the link created will point to `www.currentsite.com/currentpath/newpath`

For `[Text](/newpath)`, The HTML output is `<a href="/newpath">Text</a>` and the link created will point to `www.currentsite.com/newpath`

For `[Text](newpath)`, The HTML output is `<a href="newpath">Text</a>` and the link created will point to `www.currentsite.com/currentpath/newpath`

> So if we want to add a link to another site like `www.anothersite.com` in Markdown using `[Text](URL)`, for the `URL` part we should always use URLs with `http(s)://` headers like `[Text](https://www.anothersite.com)`.
>
> If we use something like `[Text](www.anothersite.com)`, the link generated will point to `www.currentsite.com/currentpath/www.anothersite.com`.

### Subdomain Forward for Wiki Site
Current the subdomain `wiki.satroad.com` is forwarded to our [GitHub Wiki Page](https://github.com/SATRoad/database/wiki). The redirect type is 301 (Permanent), and we forward it with masking. Whether masking will not work for https, but I still use `https` to try to get into habit of SSL.

Now we can have access to our wiki site by typing [wiki.satroad.com](http://wiki.satroad.com).

[GitHub Pages](https://pages.github.com/) is a interesting place, maybe we can try it to quickly build a sample site.

### Mail on VPS
Now our VPS can use `mail` command to send mail through our Aliyun smtp server. The package we use is [`SSMTP`](https://wiki.archlinux.org/index.php/SSMTP). The port used is port 25 with SSL/TLS enabled, however I still want to use port 465 but aliyun's server failed to response.

## 5th
I begin to study Aliyun's ECS (their name of the VPS host) today and have places order for a site. I think it's a good idea to try to deploy our image host on this site.

In the future, all the questions can be converted to images with watermark and put them on our image host, and show students in the webpage. Aliyun has support for protecting our links from being used by others on image files.

## 6th
