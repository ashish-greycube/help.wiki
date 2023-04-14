https://cloud.erpgulf.com/blog/support-forum/erpnext-upgrade-from-version-13-to-version-14-ubnutu

7 - Upgrade PIP 
<-- do with root user
```sh
curl -sS https://bootstrap.pypa.io/get-pip.py | python3.10

pip install html5lib

pip3 install --upgrade pip

sudo apt-get remove python3-apt -y

sudo apt-get install python3-apt -y



check PIP verison and confirm.

pip --version

pip 22.2.2 from /home/erpnext/.local/lib/python3.10/site-packages/pip (python 3.10)

pip3 --version

pip 22.2.2 from /home/erpnext/.local/lib/python3.10/site-packages/pip (python 3.10)
```

8- Upgrade Node <-- do with frappe user
```sh
sudo apt install curl
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
source ~/.profile
nvm install node
sudo apt-get install npm
```
12 - use 
```sh
bench switch-to-branch version-14 frappe erpnext --upgrade 
```

13 - 
bench get-app https://github.com/resilient-tech/india-compliance.git --branch version-14
bench --site *sitename* install-app india_compliance


