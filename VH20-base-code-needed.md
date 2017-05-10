VH20 base code, ... satisfy... but... its functions should be used to build pages without designer consideration:

- I can write a code that do something
- I can write a code that interact on previous code

I can need to get code1 and/or code2 within a page
=== still write 2 pages: be will hold a code like

VH20.AddReference(code1);
// something will be inserted in a document
and 
VH20.AddReference(code1); VH20.AddReference(code2);
// something will be inserted in a document
// user will be enabled too configure something

this is part of the "code encapsulation" (within a html document) that I often need to do when structure independent code implementation can be done: e.g. the google analytics code is quite the same on each page, I can write the code out of its final usage context.  The base code is available (in Google documentation), I only need to structure it in the forms expected by VH20: single page, VH20 decompose, alternate injections... until manually.

-| VH20.AddReference() make html reference or inline code injections of script, style and html content.