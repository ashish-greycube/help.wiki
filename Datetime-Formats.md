### Python

get today date
```sh
from frappe.utils import today, nowdate, now_datetime, nowtime

today_date = today() # 2024-11-11 <class 'str'>

today_date = nowdate() # 2024-11-11 <class 'str'>

today_datetime = now_datetime() # 2024-11-11 12:34:24.173512 <class 'datetime.datetime'>

current_time = nowtime() # 12:48:07.478841 <class 'str'>
```

Convert str date to datetime.date format
```sh
from frappe.utils import getdate, nowdate

today_date = nowdate() # 2024-11-11 <class 'str'>
today_date = getdate(nowdate()) # 2024-11-11 <class 'datetime.date'>

```

### Javascript

Get first day of current month and last day of current month
```sh
frappe.datetime.month_start()
frappe.datetime.month_end()
```