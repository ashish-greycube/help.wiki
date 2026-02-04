## Before Installation

Make sure you install the latest package versions by updating system packages if you are running this script on a fresh Ubuntu machine.

```
sudo apt update && sudo apt -y upgrade
```

create a non-root user by following these steps:

1. Create a new user (frappe)

```
sudo adduser frappe
```

```
Full Name []: frappe
Room Number []:
Work Phone []:
Home Phone []:
Other []:
Is the information correct? [Y]
```

2. Add the user to sudoers:

```
usermod -aG sudo frappe
```

To manually add a user to the sudoers file, follow these steps:

1. Switch to Root User:
```
su root
```

2. Edit Sudoers File:
```
visudo
```

3. Add User Entry: Add the following line under the user privilege specification:
```
frappe ALL=(ALL:ALL) ALL
```

4.Save and Exit: Press CTRL+X, then Y, and Enter to save and exit.

5. Switch to frappe user:
```
su frappe
```

6. Ensure you're on created user's home directory:
```
cd /home/frappe
```


Continue with the next steps below.

## Installation Steps

1. Clone the Repository:
```
git clone https://github.com/flexcomng/erpnext_quick_install.git
```

2. Navigate to the folder:
```
cd erpnext_quick_install
```

3. Make the script executable:
```
chmod +x erpnext_install.sh
```

4. Run the script:
```
source erpnext_install.sh
```


***

## Drop Site Steps

1. Go To Bench
```
cd frappe-bench/
```

2. Drop Site
```
bench drop-site site-name
```

3. Delete SSL CERTIFICATE
```
sudo certbot delete --cert-name site-name
```

4. once deleted need to run bench setup nginx
```
sudo service nginx stop
bench setup nginx
sudo service nginx start
sudo service nginx reload  <-- **donot forget**
```