<h1>Bulk generator functionality reference</h1>


***$header()***
This will generate a simple generic header.

*structure*
* `#header>#logoHold & #header>#navHold>#headNav`
<br><br>

***$foot(c,nav,pos)***

This will generate a simple footer based on a set of parameters.

*params*
* content: The content of the footer notice. Useful for copyright and disclaimers.
* nav: A true or false parameter. If set to true, a pos must be passed or an error will be returned.
* pos: The position of the nav in the footer. either: "l" or "r"

When mixed with proper css, pos-l can be top and pos-r can be bottom.

*Structure*
* no nav: `#footer>#footerNotice`
* with nav (flip for right nav): ```#footer>#footNavContainer>#footNav & #footer>#noticeDiv>#footerNotice```

