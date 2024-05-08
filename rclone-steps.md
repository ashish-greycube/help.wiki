login with frappe user

```
sudo -v ; curl https://rclone.org/install.sh | sudo bash
```

```
rclone config
```

No remotes found, make a new one? <br>
n/s/q> n

Enter name for new remote.<br>
name> xxxxx_backup_server_contabo_s3 

Option Storage.<br>
Storage> s3

Option provider.<br>
provider> Other

Option env_auth.<br>
env_auth> false

Option access_key_id.<br>
access_key_id> [put access key]

Option secret_access_key.<br>
secret_access_key> [put secret key]

Option region.<br>
region>

Option endpoint.<br>
endpoint> eu2.contabostorage.com

Option location_constraint.<br>
location_constraint> 

Option acl.<br>
acl> 

Edit advanced config?<br>
y/n> n 

Configuration complete.<br>
y/e/d> y

Current remotes:<br>
e/n/d/r/c/s/q> q

