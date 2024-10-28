## Dialog Fields Creation

#### Type - 1
```sh
const dialog = new frappe.ui.Dialog({
		title: __("Enter Payment Details"),
		fields: [
			{
				label: 'Party',
				fieldname: 'party',
				fieldtype: 'Link',
				options: 'Customer',
				default: frm.doc.customer,
				read_only: 1
			},
			{
				fieldtype: 'Column Break'
			},
			{
				label: 'Client Request',
				fieldname: 'reference_client_request_ct',
				fieldtype: 'Data',
				default: frm.doc.name,
				read_only: 1

			},
			{
				fieldtype: 'Section Break'
			},
			{
				label: "Perivous Payment Entry List",
				fieldname: "payment_entry_list",
				fieldtype: "Table",
				cannot_add_rows: true,
				cannot_delete_rows: true,
				in_place_edit: false,
				reqd: 1,
				data: pe_list,
				get_data: () => {
					return data;
				},
				fields: table_fields
			},
			{
				label: 'Total Amount',
				fieldname: 'total_amount',
				fieldtype: 'Currency',
				reqd: 1,
				read_only: 1
			},
			{
				label: 'Message',
				fieldname: 'msg',
				fieldtype: 'HTML',
				options: '<p class="alert alert-warning">Total Outstanding: ' + frm.doc.outstanding_amount + ' </p>',
			},
			
		],
		primary_action_label: 'Create Payment Entry',
		primary_action: function (values) {
			let update_payment_entry = values.payment_entry_list

			let pe_to_be_used=[]

			let to_be_paid_total=frm.doc.outstanding_amount
			for (let a of update_payment_entry){

				if(a.to_be_allocated > 0){
					pe_to_be_used.push({"pe_name":a.name,"allocated_amount":a.to_be_allocated,
					"reference_client_request_ct": values.reference_client_request_ct,"final_total":frm.doc.final_total,
					"to_be_paid":to_be_paid_total})
					to_be_paid_total=to_be_paid_total-a.to_be_allocated
				}
			}
			
			let user_paid_amount = values.total_amount

			if (user_paid_amount == 0 || user_paid_amount > frm.doc.outstanding_amount) {
				var msg = __("Incorrect Paid Amount: {0}", [user_paid_amount])
				frappe.throw(msg);
			}
			frappe.call({

				method: "siwar_chocolate.siwar_chocolate.doctype.client_request_ct.client_request_ct.update_payment_entry",
				args: {
					"pe_to_be_used": pe_to_be_used,
					"dt": cur_frm.doc.doctype,
					"dn": cur_frm.doc.name,
				},
				callback: function (response) {
					console.log('response', response)
				}
			});
			// close the dialog box
			dialog.hide();
		},
	})
```