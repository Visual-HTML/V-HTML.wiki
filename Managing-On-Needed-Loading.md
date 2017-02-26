The question is simple:

how can I make use of 
* attachEvent
* addEventListener
no matter it's old history, this remain true for other instructions/cases.

VH2017.attachEvent(element, event, handler, cancelBubble); // = developers must know that this code exist ?

2. how to reduce code complexity at function call level ?  That is after having identified attachEvent as the function to use, replace current code with only a call to [return] attachEvent(... 

If possible VH2017 will provide properties read/write to allow the structure to remain unchanged, with all dangers, and get empowered with other codes.  So the "what" : replace this element with..., insert this between before this...

The first level of this functionality will be made on designer code.
Editor can inform a designer of an empty document, but what if there is no designer ?
