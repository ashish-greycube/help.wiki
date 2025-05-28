#### Download Formatted Excel

in .py
```
from frappe.utils.xlsxutils import build_xlsx_response

@frappe.whitelist()
def download_formatted_excel(name=None):
    doc = frappe.get_doc("BOM Uploader MW", name) if name else None
    print("Downloading formatted Excel file...")
    data = [
        ["", "", "Dam code", doc.gg_name],
        ["", "", "ORDER NO", doc.order_no],
        ["", "", "CLIENT", doc.client],
        ["", "", "PROJECT", doc.project],
        ["", "", "WT (kg)", doc.total_weight],
        [],
        [
            "Row No",
            "Parent FG",
            "BOM Item Code",
            "SR NO",
            "DESCRIPTION",
            "LENGTH",
            "WIDTH",
            "OD",
            "ID",
            "THK",
            "MATERIAL",
            "TYPE",
            "QTY",
            "GAD/,MFG",
            "CUTTING",
            "BENDING",
            "ASSEMBLY",
        ],
    ]
    return build_xlsx_response(data, "BOM_Uploader_MW.xlsx")
```
in .js
```
frappe.ui.form.on("BOM Uploader MW", {
	download_formatted_excel(frm) {
        open_url_post(
		       "/api/method/mech.mech.doctype.bom_uploader_mw.bom_uploader_mw.download_formatted_excel",
			{
                        name: frm.doc.name,
			}
		    );
	},
});
```

#### Read Excel

```
from frappe.utils.xlsxutils import read_xlsx_file_from_attached_file

@frappe.whitelist()
def read_excel(self):
    file_doc = frappe.get_doc("File", {"file_url": self.import_excel})
    data = read_xlsx_file_from_attached_file(fcontent=file_doc.get_content())
    print(data, "--")
```