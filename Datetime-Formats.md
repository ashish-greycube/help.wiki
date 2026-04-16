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

Add days, months, in date
```sh
from frappe.utils import getdate, nowdate, add_to_date, add_days, add_months

today_date = nowdate() # 2024-12-11 <class 'str'>

next_month = add_to_date(nowdate(), months=1) # 2025-01-11 <class 'str'>
previous_month = add_to_date(nowdate(), months=-1) # 2024-11-11 <class 'str'>
next_month = add_months(nowdate(), 1) # 2025-01-11 <class 'str'>
previous_month = add_months(nowdate(), -1) # 2024-11-11 <class 'str'>

next_day = add_to_date(nowdate(), days=1) # 2024-12-12 <class 'str'>
previous_day = add_to_date(nowdate(), days=-1) # 2024-12-10 <class 'str'>
next_day = add_days(nowdate(),1) # 2024-12-12 <class 'str'>
previous_day = add_days(nowdate(),-1) # 2024-12-10 <class 'str'>
```

Get first and last day of any month
```sh
from frappe.utils import get_first_day, get_last_day

current_month_start_date = get_first_day(date)
current_month_end_date = get_last_day(date)
```

Get Day ( e.g. Sunday )
```sh
from frappe.utils import get_weekday

day = get_weekday(self.posting_date)  #Sunday
```

Get difference between two dates
```sh
from frappe.utils import date_diff

start_date = 2024-11-11
end_date = 2024-11-16

no_of_days = date_diff(end_date,start_date) # 5
```

Get difference between two time fields
```
from frappe.utils import add_to_date, flt, get_datetime, time_diff_in_hours, time_diff_in_seconds

diff_seconds = frappe.utils.time_diff_in_seconds(self.to_time,self.from_time)
diff_hours = frappe.utils.time_diff_in_hours(self.to_time,self.from_time)
```
### Javascript

Get first and last day of current month
```sh
frappe.datetime.month_start()
frappe.datetime.month_end()
```

Get today date and add or subtract from date
```sh
let today = frappe.datetime.nowdate()   // '2024-12-02' <'string'>
let one_month_before_today = frappe.datetime.add_days(frappe.datetime.nowdate(), -30)  // '2024-12-02' <'string'>
```

Get Difference between two time fields
```sh
// if typeof(frm.doc.from_time) = String then convert as below
let from_time = moment(frm.doc.from_time, "HH:mm:ss");
let to_time = moment(frm.doc.to_time, "HH:mm:ss");

// Formula 1 ( For a float (e.g., 8.5 hours))
let seconds = to_time.diff(from_time, 'seconds', true)

// Formula 2
let hours = frappe.datetime.get_hour_diff(to_time, from_time);
```