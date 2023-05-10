### To create a print format which has different or custom page size of pdf, can apply below css:<br>

**Apply below css style in custom CSS section of print format. [Note:.print-format is standard class of pdf]**<br>

`.print-format {`<br>
        `page-size: Custom;`<br>
        `orientation: Landscape;`<br>
        `page-width: 150mm;`<br>
        `page-height: 70mm;`<br>
        `margin-top:2mm;`<br>
        `margin-left: 19mm;`
        `margin-bottom: 0mm;`
  `}`<br>
These are main properties to create custom size of padf page.It will adjust page size as per custom dimensions like width:150mm and height:70mm<br>

**To create div in page,can apply following css:<br>**
`.reddiv {<br>`
    `width: 99mm;<br>`
    `height: 40mm;<br>`
    `margin-left: 19mm!important;<br>`
    `margin-top:2mm;<br>`
  `}<br>`
It will create another div inside given page size.You can add other properties also to adjust the div inside page.

**So HTML will be like:<br>**
`<div class="reddiv" style="border:1px solid black;padding:1mm;background-color:red;">`<br>
    `<!-- content of red div goes here -->`<br>
 `</div>`<br>
