[1] Create standard print format. Leave custom format unticked.<br>
[2] Go to Edit format.<br>
[3] Remove total price section that is already present.<br>
[4] Add new section below item table. Drag & Drop custom HTML field inside it.<br>
[5] Write your own custom HTML code as per requirement for total price section values.<br>
[6] Here is the example how to write custom HTML code,<br>

> <div class="row section-break totalsection" style="position:fixed!important;bottom:0px!important;width:100%;">
>    
>    <div class="col-xs-6 column-break" style="width:50%;"></div>
>    
>    <div class="col-xs-6 column-break text-right" style="width:50%;">
>        
>        <div class="row" >
>            <div class="col-xs-5" style="width:40%;">
>                <label>Total:</label>
>                
>            </div>
>            <div class="col-xs-7 text-right" style="width:60%;">
>                
>                {{doc.total}}
>            </div>
>        </div>
>        
>         <div class="row">
>            <div class="col-xs-5">
>                <label>Grand Total:</label>
>                
>            </div>
>            <div class="col-xs-7 text-right">
>                
>                {{doc.grand_total}}
>            </div>
>        </div>
>        
>         <div class="row">
>            <div class="col-xs-5">
>                <label>Rounded Total:</label>
>                
>            </div>
>            <div class="col-xs-7 text-right">
>                
>                {{doc.rounded_total}}
>            </div>
>        </div>   
>    </div> 
> </div> 

[7] Imp code line :   
`<div class="row section-break totalsection" style="**position:fixed!important;bottom:0px!important;**width:100%;">`