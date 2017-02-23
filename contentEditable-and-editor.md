Wrapper logic is to add a click handler on all HTMLElement: and -that's it-, what designers will do on them remain their code.

I have tried to build on top of the designMode, contentEditable, but soon code needed added instructions to manage a word/notepad like

Everything....? IT4SLESSSIMPLETHANONADONTCSHARPPOGRAMBUTGOODTHINGSCOMEINMYCODESURFACE

-inline edit
-wrap and get default event set on a subset of elements  (content | designer content
-some specific code due to user-agent

Next ?
- build a version of the editor that use a bootstrap template and allow to edit it on the fly
- prepare the user-agent specific code: find a way to transform this:

	try { document.head.querySelector('#VH2017-Designer-Styles').remove(true); console.log("used:.remove(true)"); } 
	catch(xcp) {		
		try {
		document.head.querySelector('#VH2017-Designer-Styles').removeNode(true); console.log("used:.removeNode(true)"); 
		} catch(xcp) { 
		document.head.removeChild(document.head.querySelector('#VH2017-Designer-Styles')); console.log("used:.removeChild(elt)"); }
		finally { console.log("cross-browser"); };		
	} 
	finally { console.log("cross-browser"); };


to one instruction ? in coding, that is: this code or something looking like will initialize "things" to allow to always speak with "Node removeChild(Node child);"

Challenge : ensure it works (this try catch cascade make it work on all tested browsers), rather difficult step: encapsulate this avoiding to repeat try/catch at each call.
------------AS IF THE EDITOR SELF-INSTALL WITH THE RIGHT CODE
------------You tell how to do it differently (here 3 cases) but initialization do what you do when you install a program  : I'm On Windows 10, so in the download I select the Windows 10 version and not the Mac OS one....
Simple to identify, look hard to manage.
I repeat: no fear ! : !important : only the useful code must reside in memory! This mean that these 11 lines must turn back to 1 instruction.( my current idea is to manage this is using expando on the HTML element.---------get my parent (in the spec they say a node can't remove itself, .. even if some browsers will provide a remove on the html element )
So: .remove is defined : ok nothing to do
.remove() undefined : initialization : 1 identify the function removeChild|removeNode
when processing elements set also .remove() to the correct function this.removeNode(true) or this.parentNode.removeChild(this);  weiiiiiiiiiiiiiiiiiirdddd.... ok let's try this!

