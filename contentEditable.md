contentEditable="yes" set on the body [20170213-IE-contentEditable.html](https://visual-html.github.io/V-HTML/20170213-IE-contentEditable.html)

[5.6.1. Making document regions editable: The contenteditable content attribute](https://www.w3.org/TR/html51/editing.html#making-document-regions-editable-the-contenteditable-content-attribute)


Behavior on Windows IE10: 
* open a blank web page, cursor blinking, 
* the cursor blinking ready to type something
* default tag is a [p element](https://www.w3.org/TR/html51/single-page.html#the-p-element) and each return close the p and begin a new one
* shift+enter introduce a [br element](https://www.w3.org/TR/html51/single-page.html#the-br-element)


Behavior on Chrome:
* open a blank web page, you need to click on the workspace to get the cursor blinking
* then it become complex: they use [div element](https://www.w3.org/TR/html51/single-page.html#the-div-element), but empty div element do not show, you need something in it, so they use br element within each line, beginning typing or pressing enter change the document content
* each time you press enter you get a new line (div+br) 
* if you start typing, it's a text surrounded by no tag, followed with div elements
* if you press enter (at start) you get 2 divs, focus/editing the second div
* shift+enter introduce a br

The fact that both use different tags to generate new lines don't cause to review current editor solution.
current editor principle: I can state/replace a p tag to an h1, I can state/replace a div element to a [h1 element](https://www.w3.org/TR/html51/single-page.html#the-h1-h2-h3-h4-h5-and-h6-elements)

For Chrome some processing may be needed to deal with a begin typing or begin with enter.
//TODO: in the document this element is a text with data to process in order to surround it by div/p/... 

As is beginning for both with a body set to contentEditable do not disturb the tag support (editor to build) and, more important, scripting (I can add an input element add some code to the clicked event).

**This difference in generated code will strengthen the assumptions made for editor's functionalities.**