[https://www.w3.org/TR/html/single-page.html#how-to-catch-mistakes-when-writing-html-validators-and-conformance-checkers](1.9.3. How to catch mistakes when writing HTML: validators and conformance checkers)

This section is non-normative.

Authors are encouraged to make use of conformance checkers (also known as validators) to catch common mistakes. The W3C provides a number of online validation services, including the [https://validator.w3.org/nu/](Nu Markup Validation Service).

----------------------------------------

> At this time: rely on conformance of starter codes, users combining elements must know or be able to adapt code structure

> Next: support validation info, such as in Visual Studio with information get from validation service, this will only bring simplified validation process avoiding to save/copy code and access validation service

> Active role: process will check, find possibilities of changes to do, submit for confirmation to user or make changes without confirmation

----------------------------------------

Rem: it's an object oriented GUI: where graphical support disappear mean a missing code generator is missing
here the reference is FileMaker (the 90's version and... heu...) InfoPath.  Visual Studio: on a wmp embedded object, on data grid on a relational db schema, Workflow Service (?)... so a lot of work still to do... design a framework where custom controls and controllers is quite infinite, according to current code version : change heading is part of the editor code for testing purpose but it must become the validator of the custom control.

As a first step I will remove function Align(elt, align) {... and function injectHTML(e) {... from designer code
Add a generic code allowing to put those codes when needed.  This involve another solution at panels level.
.................................................................................. OK, let's try !

