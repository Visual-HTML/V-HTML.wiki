* seem a context on which to build
* provide editing functions in its mode, general: typing text, return create new (append) an html element
an html element : 
ie10 = new p element begin with text node pressing enter surround with a p 
chrome: first text node then new div elements 
---------complex context, need deep learning of fundamentals and default functionalities to base a code
* in a ie test the behavior "suite of p" become "a p holding p", but with some styles set, so I removed styles and it turn back a result of "a suite of p"...

The other option is to forget this "start mode": handle everything and go to contentEditable only when user has acted for (double-clicking?... . but it sound deceiving to leave that Word like blank page...

* contentEditable: designer content must be flagged contentEditable=false (initialization process cause no special issue)

* remove from designer code styling considerations:
<style title="style editing">
body { background-color:white; }
*[data-VH2017-hndk]{ min-height: 22px; }
*[data-VH2017-hndk]:active { background-color: #666666; color:#CCCCCC; }
*[data-VH2017-hndk]:hover { background-color: #999999; color:#666666; }
*[data-VH2017-hndk]:focus { background-color: default; color: inherit; border-bottom: 1px solid deepskyblue; }
*[contentEditable=true] { background-color: red; }
</style>

*** currently working on addressing (like a pointer) elements: **
**1) from a blank editable page**
**2) from a page with content in the body element**
**------------ test case:**
*** apply/specify using inline style (paragraph align)**
*** inject html using starter code**
*** replace element (format using headings)**

