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

Option bucket_object_lock_enabled.<br>
bucket_object_lock_enabled>

Edit advanced config?<br>
y/n> n 

Configuration complete.<br>
y/e/d> y

Current remotes:<br>
e/n/d/r/c/s/q> q


Create Bucket in contabo.

Create backup_script.sh file on bench.
```
cd home/frappe/frappe-bench
```
```
touch backup_script.sh
```

put below code in backup_script.sh file.

```
rclone_remote_name="[remote_name]"
remote_bucket_name="[remote_bucket_name]"
frappe_bench_path="/home/frappe/frappe-bench"
frappe_sites_path="/home/frappe/frappe-bench/sites"
app_version_file='/app_version.json'

# ip4=$(/sbin/ip -o -4 addr list eth0 | awk '{print $4}' | cut -d/ -f1)
cd $frappe_bench_path
bench --site all list-apps >> all_apps_on_server.txt
rclone copy all_apps_on_server.txt $rclone_remote_name:$remote_bucket_name

#for each site 
cd $frappe_sites_path
for f in */ ;
do
        local_site_name=${f%/}
        if [ "${local_site_name}" != "assets" ]; then
                echo "$local_site_name"
                        cd $frappe_bench_path
                        local_site_backup_path="/home/frappe/frappe-bench/sites/${local_site_name}/private/backups"
                        remote_backup_path="${remote_bucket_name}/${local_site_name}"
                        echo $remote_backup_path
                        echo "Backup Starts - "$local_site_name
                        /usr/local/bin/bench --site $local_site_name execute frappe.utils.change_log.get_versions > $local_site_backup_path$app_version_file
                        /usr/local/bin/bench --site $local_site_name backup --with-files
                        # delete all but 5 newest files [1 backup has 5 files i.e. private/public/site_config/DB and app_version]
                        cd $local_site_backup_path

                        ls -F *backup.json | head -n -1 | xargs -d '\n' rm -f --
                        ls -F *sql.gz | head -n -3 | xargs -d '\n' rm -f --
                        ls -1tr | head -n -7 | xargs -d '\n' rm -f --

                        cd $frappe_bench_path
                        # create bucket
                        # rclone mkdir $rclone_remote_name:$remote_backup_path
                        rclone sync $local_site_backup_path $rclone_remote_name:$remote_backup_path
                        echo "Backup Ends- "$local_site_name            
        fi
done
```

Add below cron job in frappe's crontab.

```
crontab -e
```

```
0 3 * * * /bin/sh /home/frappe/frappe-bench/backup_script.sh >> /home/frappe/frappe-bench/logs/autobackup_log.log 2>&1
```


Once rclone setup is done...run below command from bench to manually check if rclone is working or not.

```
/bin/sh /home/frappe/frappe-bench/backup_script.sh
```

