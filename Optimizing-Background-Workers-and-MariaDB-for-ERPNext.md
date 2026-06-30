## 1. Check Server Memory and Disk Usage

Check the available memory:

```bash
free -h
```

Check disk usage:

```bash
df -h
```

Based on your server's RAM, determine the appropriate number of background workers and Gunicorn workers. You can refer to ERPNext/Frappe documentation or search online for recommended values.

## 2. Check the Number of CPU Cores

```bash
nproc
```

## 3. Update `common_site_config.json`

Open the common site configuration file:

```bash
cd frappe-bench
nano sites/common_site_config.json
```

Update the following values as required:

- `background_workers`
- `gunicorn_workers`

## 4. Apply Configuration Changes

After making changes to the configuration, run the following commands:

```bash
cd /home/frappe/frappe-bench
```

Take backup of nginx.conf and supervisor.conf
```bash
cd config
~/frappe-bench/config$ cp supervisor.conf supervisor.conf_[date]_[month]
~/frappe-bench/config$ cp nginx.conf nginx.conf_[date]_[month]
```


```bash
bench setup supervisor
bench setup nginx

sudo supervisorctl reread
sudo supervisorctl update

sudo systemctl reload nginx
```

> **Important:** These steps are mandatory after changing the server configuration.

---

# MariaDB Optimization

## Configure `innodb_buffer_pool_size`

> **Explanation:** [innodb-buffer-pool-size = 5462M Default 128M is very low. Expert opinion is that it should be 70-80% of total memory $htop for 16GB = 12806M for 8GB = 6144M for 4GB = 3436M for 2GB = 1638M]


> **Note :** The default value of `innodb_buffer_pool_size` (128M) is usually too low for production servers.
> A common recommendation is to allocate **70% to 80% of the total server RAM** to the InnoDB buffer pool.


## Edit the MariaDB Configuration File

```bash
sudo nano /etc/mysql/my.cnf
```

Under the `[mysqld]` section, add or update:

```ini
[mysqld]
innodb_buffer_pool_size=6144M
```

Adjust the value according to your server's RAM.

## Restart MariaDB

```bash
sudo systemctl restart mariadb
```

## Verify the Configuration

Login to MariaDB:

```bash
mysql -u root -p
```

Check the configured buffer pool size:

```sql
SELECT @@innodb_buffer_pool_size/1024/1024/1024;
```

The query returns the value in **GB**, allowing you to verify that the configuration has been applied successfully.