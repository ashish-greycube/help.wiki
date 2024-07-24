### Case 1 :
filter conditions are from only one doctype 

i.e doctype: Stock Entry <br>
    field : item_code <br>
    conditions: is_stock_item = 1 & is_customer_provided_item = 1 <br>

**Solution :** 

stock_entry.js
```sh
frappe.ui.form.on("Stock Entry", {

    onload: function(frm){
        frm.set_query("item_code","items", function (doc,cdt,cdn){
            if (frm.doc.stock_entry_type=="Handling Loss" || frm.doc.stock_entry_type=="Audit Shortage" || frm.doc.stock_entry_type=="Cargo Received") {
                return {
                    filters: {
                        is_stock_item: 1,
                        is_customer_provided_item: 1
                    }
                };       
            }else{
                return {
                    filters: {
                        is_stock_item: 1                 
                    }  
                } 
            }
        })
    }
})
```

### Case 2 :

filter conditions are from different doctype 

i.e doctype : Rake Dispatch <br>
    field : grade <br>
    condition: show list of commidity which is mentioned in vessel's child table <br>

**Solution :**

rake_dispatch.js

```sh
frappe.ui.form.on("Rake Dispatch", {
    setup(frm) {
        frm.set_query("grade", "rake_prelim_entry", function (doc, cdt, cdn) {
            let row = locals[cdt][cdn];
            if (row.vcn_no) {
                return {
                    query: "kict.kict.doctype.rake_dispatch.rake_dispatch.get_unique_grade_list",
                    filters: {
                        vessel_name: row.vcn_no
                    },
                };
            }
        });
    },
});
```

rake_dispatch.py

```sh
@frappe.whitelist()
@frappe.validate_and_sanitize_search_inputs
def get_unique_grade_list(doctype, txt, searchfield, start, page_len, filters):
	vcn_no = filters.get("vessel_name")
	return frappe.get_all(
		"Vessel Details",
		parent_doctype="Vessel",
		filters={"parent": vcn_no},
		fields=["distinct grade"],
		as_list=1,
	)
```