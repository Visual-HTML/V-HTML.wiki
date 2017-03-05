* Working from online version, saving at another location, re-open from file manager:

On IE: Press F12 and use the Save As from the HTML panel (to be sure click refresh prior to save the file
result: you get a local copy of your document, nothing is on the web, your document and editor is local and ready to be continued

On IE: Save As from the File Menu - Webpage, Complete - .htm
! it don't save your edits, this only access web page (the default editor page) and save it to the location you defined
in other words: you get only the editor local to your computer, it re-open with the same content you get on the web

Managed code to work based on Save As from browser's File menu--- the Save As any Windows user will think to : they will get a local version of the editor, it's cool (if I reach the full objective you could get an editor with all tools local from which to start editing files, ... but using the editor's save as ! 
but subsequent save make code degraded and editor completely bug, overwriting files of this type (.htm extension) can also make the editor t not work (a delete of the files is needed)

//TODO: check all other file types


On Chrome, More Tools, Save page as:
Webpage, Complete .html
User edits saved also, code seem to work but CSS aren't loaded

Access to CSS stylesheet at 'file:///C:/Users/.../Visual%20HTML%202017_files/bootstrap.min.css' from origin 'null' has been blocked by CORS policy: Invalid response. Origin 'null' is therefore not allowed access.

Webpage, HTML Only .html
Also download code from web server, so any editor's logic is not active : example: missing script file is added by editor's code, if the initial document don't manage missing file, no support to get the script is opened


//TODO:....


* Working from online version, saving at another location (another web server), re-open from web server url:


//TODO:


It seem clear that an editor's save as is needed !