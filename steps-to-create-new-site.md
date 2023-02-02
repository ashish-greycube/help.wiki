[1] create site

`bench new-site ploto.etqansoft.com --db-name ploto13 --install-app erpnext`

Administrator pwd: Pl_dmin2023#sdfE

`bench --site ploto.etqansoft.com install-app limit`


[2] create A record
https://my.bluehost.com/hosting/app#/domains/manage/etqansoft.com/dns
ploto.etqansoft.com
144.91.73.131


[3] create SSL: [link](https://github.com/jigneshpshah/greycube_helpmanual/wiki/SSL-installation-via-certbot#b-get-certificate)

`sudo service nginx stop`

`sudo certbot certonly --standalone`

ploto.etqansoft.com

Certificate is saved at: 
Key is saved at:         

"ssl_certificate":"/etc/letsencrypt/live/ploto.etqansoft.com/fullchain.pem",
"ssl_certificate_key":"/etc/letsencrypt/live/ploto.etqansoft.com/privkey.pem"

`nano sites/ploto.etqansoft.com/site_config.json`

`bench setup nginx`

check in browser https://ploto.etqansoft.com/#login

[4]entry on our site

https://flexgc.greycube.in/app/site/new-site-1