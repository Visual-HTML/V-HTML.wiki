A designer is an environment where you can specify what you modeling.
An artboard is the surface where you add elements and point at them.

Here it's clear, the artboard is the browser page.
The designer add common graphical designer tools: menu, contextual (one/several) menu, controls... 

In some testing code I added buttons to change an element's tag.
But is it what user need ? In IE10, designMode = "on", put the browser in some basic editor like wordpad, add links, images, type text... knowing Microsoft, there is maybe an object to use in .Net allowing you to add code (no matter if this extension is possible) that's just what our Editor must do: expose an extensible model in browser's environment, nothing is part of the solution, defaults and customization also.  Avoiding to deep learn or be constrained by some code solutions.



_Template_ has an active role, ideally bidirectional maintenance of the template, changes in template must be applied to all documents using that template, needs encountered during document authoring should/must/may update template code.  

_Starter Code_: is a template code added with no embedding, it help just make things quicker and/or simply.

Difference between both at end-user level : none.

_Designer_ : handle all interactions to generate code, drag/drop objects, suite of wizards, options, ... to act on one or several objects.

_Custom Control_ : is a code that can be loaded by a designer, ... and dropped as new content.

