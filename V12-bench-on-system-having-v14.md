### To create v12 bench on system which has already v14 bench, do following steps:
```
[1] Required Packages are already installed in system. So no need to do it again.
like: git,MySQL server,Redis Server, libfontconfig wkhtmltopdf, curl, yarn.
[2] Python version 3.8 is required. If not, then run:
   ```
     sudo apt-get install python3-dev
     sudo apt-get install python3-setuptools python3-pip
     sudo apt-get install virtualenv
     sudo apt install python3.8-venv
   ```
[3] v14 bench uses latest version of node 18. So for v12 bench, node v16 is required.
[4] nvm is already installed in system. Can check nvm is there or not and which node version is by default running by below command:
    ```
     nvm ls
   ```
[5] Now just install node v16 by following command:
   ```
     nvm install 16
   ```
[6] Run below command to use node v16:
    ```nvm use 16
    ```<br>
[7] Now run below command to initialize frappe bench of branch version 12:
    ```
bench init /home/greycube/v12-bench --frappe-path https://github.com/frappe/frappe --frappe-branch version-12 --python /usr/bin/python3.8
    ```

Note: All these commands run from frappe user.
```


