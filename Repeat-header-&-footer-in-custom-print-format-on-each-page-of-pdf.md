**Follow following steps:**

1. 1. Create letter head.
     Letter head & footer based on HTML. And write HTML content over there.
2. Open Print Settings
    Enable Repeat Header and Footer in PDF
    Enable Print with letterhead
    Enable Allow Print for Draft
    Enable Send Print as PDF
    Select Print Style : Mordern
3.  In print format:

   For header write following code:

   `{%- from "templates/print_formats/standard_macros.html" import add_header, render_field, print_value, fieldmeta,
	get_width, get_align_class with context -%}
	
{% for page in layout %}
<div class="page-break">
	<div {% if print_settings.repeat_header_footer %} id="header-html" class="hidden-pdf" {% endif %}>
	    {{ add_header(loop.index, layout|len, doc, letter_head, no_letterhead, footer, print_settings) }}
	</div>
{% endfor %}`

For footer write following code:

`{% if print_settings.repeat_header_footer %}
	<div id="footer-html" class="visible-pdf">
		{% if not no_letterhead and footer %}
		<div class="letter-head-footer">
			{{ footer }}
		</div>
		{% endif %}
		<p class="text-center small page-number visible-pdf">
			{{ _("Page {0} of {1}").format('<span class="page"></span>', '<span class="topage"></span>') }}
		</p>
	</div>
	{% endif %}`