Each device bring its own specifics, the test case is simple

Priority1 : Test the code on the OS defaults : eg. PC, Windows 10 Edge, iOS Safari xx.y?
Priority2 : A browser out of it's OS... eg. Chrome on Windows 10
Priority3 : previous possible combinations : Windows 7 Safari xx.y


This will help the editor to polymorph on loaded code, at start you use a user-agent, when you change of device (maybe of user-agent) you will experience trouble, until the code manage this by loading the "same code" for this device...

To validate this I can make my editor run on Windows XP Safari, Windows 7 Opera 555... this is the same case...
Another option is to rely on libraries such as jQuery ? to discuss...
The editor is build on the network, it will rely heavily on resources locations and dynamic loading, encapsulation, 
polymorphism (at start heavily relying on loosely type : I can load anything I want on what I want) to avoid loading thousands of lines of codes that will not really used because of the cross-browser support.

So for cross-browser support, I can specify them as advised by the specification, some vendors can provide they own...
If it works simply adding them OK, but the editor will also provide the ability to handle one style sheet code for IE
and another for Safari... this will reduce the number of instructions need but put the developer in this reduced context
and the 'difficulty' will be placed in the file management.

Editor must be able to filter codes on user-agents, manage styles on the current device, a user can edit a page on a phone and tell that for this device, the title must be black on white/transparent while the @media screen is color white on yellow background...

So the CSS media target will be used, or chosen or the default because of the device, thus the user-agent will also 
be used (even if until this time, it isn't a good idea)... I have made so much pages where requirements where simple
but run in a lot of code that led to the conclusion that a specific code for the user-agent will become clearer and avoid
the browser to load and process instructions...