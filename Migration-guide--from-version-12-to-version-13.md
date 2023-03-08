### 1. To get IP address of running site, run following command:
       `ping [site name]`
### 2. Go to your frappe-bench directory. Then take database backup of running site:
       `$bench --site [site name] backup --with-files`
### 3. Update your site from version 12 to version 13:
     `bench switch-to-branch version-13 frappe erpnext --upgrade`
### 4. Restore database to new version:
    `$bench --site [site name] restore /home/greycube/[dbfile]`
### 5. Migrate database to new version:
  `bench --site [sitename] migrate`
### 6. Update the assets:
   ` bench build`
### 7. Restart the server:
      `sudo service supervisor restart`
8. `bench restart`



