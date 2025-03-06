### Throw
```
frappe.throw({
           title: __("Not Available"),
	   message: __('Item Code: {0} is not available under warehouse {1}.', [bold_item_code, bold_warehouse]),
           indicator: 'orange'
	   });
```

***
### Action On Tab Change

```
$('a[data-toggle="tab"]').on('shown.bs.tab', function (e) {
                var target = $(e.target).attr('data-fieldname');
                if (target === 'tab_3_tab') {
                    console.log("ACTIVEEEE")
                } else {
                    console.log("ELSEEEEEEE")
                }
            })
```

Note: call this 'onload' or 'onload_post_render' event