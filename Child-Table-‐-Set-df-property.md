**1. Set Options for Auto complete ( child level ) field from parent level field**

.js file
```
frm.call("get_season_types").then(({message: types}) => {
	frm.fields_dict.child_table_field_name.grid.update_docfield_property(
	'season_type', // <--- field name
	'options',     // <--- property
	(types)        // <--- value
	);
```

.py file
```
@frappe.whitelist()
def get_season_types(self):
	season_details = frappe.db.get_all("Release Education Allowance ST",
			filters={"activate":"Yes","education_year":self.educational_year}, 
			fields=['name'])
```


**2.Change property of any child table field for one row only**

```
frm.fields_dict.child_table_field_name.grid.grid_rows[row_number].docfields[field_idx].read_only=0
frm.fields_dict.child_table_field_name.grid.refresh()
```

**3.Hide one column of child table for one row only**

```
frm.fields_dict['child_table_field_name'].grid.grid_rows_by_docname[row_docname].toggle_display('corner_height', true);
```

**4.Hide Add Row / Delete Button of child table**

```
setup: function (frm) {
        frm.trigger("hide_grid_add_row");
    },

    hide_grid_add_row: function (frm) {
        setTimeout(() => {
            frm.fields_dict.child_table_field_name.grid.wrapper
                .find(".grid-add-row")
                .remove();
        }, 100);

        setTimeout(() => {
            frm.fields_dict.child_table_field_name.grid.wrapper
                .find(".grid-remove-rows")
                .remove();
        }, 100);
    },
```
