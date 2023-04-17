* `Run below commands by frappe user`
* `wkhtmltopdf -V`
* It should be wkhtmltopdf 0.12.5 (with patched qt)
```sh
sudo apt-get remove wkhtmltopdf
cd /tmp
wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2_amd64.deb
sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2_amd64.deb
sudo apt-get install xfonts-75dpi
wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.focal_amd64.deb
sudo dpkg -i wkhtmltox_0.12.5-1.focal_amd64.deb
sudo cp /usr/local/bin/wkhtmlto* /usr/bin/
sudo chmod a+x /usr/bin/wk*
cd ..
wkhtmltopdf -V
```

***

if required
* `sudo apt-get install xfonts-75dpi`