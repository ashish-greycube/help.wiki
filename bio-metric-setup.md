Device: eTime Track Lite
OS : windows 10

* install python 10 : https://www.digitalocean.com/community/tutorials/install-python-windows-10 : python --version
* https://github.com/frappe/biometric-attendance-sync-tool/releases
* ensure folder /user has write access. create empty local_config.py
* https://docs.erpnext.com/docs/v13/user/manual/en/setting-up/articles/integrating-erpnext-with-biometric-attendance-devices


https://github.com/frappe/biometric-attendance-sync-tool


***
![image](https://user-images.githubusercontent.com/29812965/231136959-28520888-abf2-4077-955f-59afb14b13aa.png)

***
Run : C:\Program Files\auto_attendence_greycube\biometric-attendance-sync-tool-v1.0-win64\attendance-sync.exe


***
https://github.com/frappe/biometric-attendance-sync-tool/releases/
https://github.com/frappe/biometric-attendance-sync-tool/releases/download/v1.0/biometric-attendance-sync-tool-v1.0-win64.zip

Say it is downloaded to "C:\Program Files\auto_attendence_greycube\biometric-attendance-sync-tool-v1.0-win64\"
put empty local_config.py
attendance-sync.exe <-- run once to fill up local_config
empty logs folder

https://www.splinterware.com/download/ssfree.exe
![2023-04-19_13-11](https://user-images.githubusercontent.com/29812965/233004818-fab6f145-6e49-4b7c-902e-cf3045734648.png)

```
C:\Program Files\Python310\python.exe
-c "from erpnext_sync import main; main()"
C:\Program Files\auto_attendence_greycube\biometric-attendance-sync-tool-v1.0-win64
```
### shift type to be defined and mentioned in config file
```
shift_type_device_mapping = [
    {'shift_type_name': 'Shift1', 'related_device_id': ['test_1','test_2']}
]
```
for hourly shift_type.process_auto_attendance_for_all_shifts to run and mark attendance, following fields should have value

![image](https://github.com/ashish-greycube/help/assets/29812965/e8643e5c-c09e-44f8-aabf-89f3f1e09460)
