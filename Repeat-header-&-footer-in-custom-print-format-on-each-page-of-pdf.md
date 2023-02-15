**Follow following steps:**

1. Run following command first to check wkhtmltopdf version
     wkhtmltopdf -V
     It should be wkhtmltopdf 0.12.5 (with patched qt)
2.   Open Print Settings
  
    Enable Repeat Header and Footer in PDF
    
3.  In print format:

   For header write following code:


`{%- from "templates/print_formats/standard_macros.html" import add_header, render_field, print_value, fieldmeta, get_width, get_align_class with context -%}`

`{% if print_settings.repeat_header_footer %}`<br>
    `<div id="header-html" class="hidden-pdf">`<br>
        `{% if letter_head and not no_letterhead %}`<br>
            `<div class="letter-head">{{ letter_head }}</div>`<br>
        `{% else%}`<br>
             Your custom header code<br>
        `{% endif %}`<br>
   `</div>`<br>
`{% endif %}`<br>

`{% if print_settings.repeat_header_footer %}`<br>
`<div id="footer-html" class="hidden-pdf">`<br>
    `{% if not no_letterhead and footer %} <br>
      <div class="letter-head-footer"> {{ footer }} </div>`<br>
    `{% else %}`<br>
        Your custom footer code<br>
 `{% endif %}`<br>
`</div>`<br>
`{% endif %}`<br>
