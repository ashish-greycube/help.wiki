**Step 1 : Create custom button**

```
frappe.ui.form.on("Purchase Invoice",{
    refresh: function(frm) {
        console.log("Print")
        frm.add_custom_button(__("Download XML"), function() {
            // create_xml_file_and_attach_to_doc(frm)
            window.open(
		`/api/method/tally_xml.api.download_xrechnung?invoice_id=${encodeURIComponent(
			frm.doc.name)}`,
		"_blank"
	);
        });
    }
})

```