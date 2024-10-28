### Dialog Fields Creation

```sh
const table_fields = [
		{
			fieldtype: "Link",
			fieldname: "name",
			options: "Payment Entry",
			label: __("PE"),
			read_only: 1,
			in_list_view: 1,
			columns: 2
		},
		{
			fieldtype: "Currency",
			fieldname: "unallocated_amount_for_cr_cf",
			label: __("Unallocated Amount"),
			read_only: 1,
			in_list_view: 1,
		},
		{
			fieldtype: "Currency",
			fieldname: "to_be_allocated",
			label: __("To Be Allocated"),
			in_list_view: 1,
                }
```