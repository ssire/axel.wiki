AXEL is a Javascript library that turns document templates into XML authoring applications that run in the browser. Read the [[XTiger XML Specification|http://ssire.github.com/xtiger-xml-spec/]] to learn the document template syntax. Read the [[architecture overview|Architecture]] page to get an introduction to AXEL Javascript code organization. 

## AXEL Roadmap

### Current planning (AXEL [[latest version|http://ssire.github.com/axel]] number in bold)

* 1.3.0 : suppression of service API and services, introduction of [[$axel() wrapped set|Wrapped-set]] function, introduction of [['event' filter|The-'event'-filter]], finalization of [[$axel.plugin object|Plugin-API]]  to register and write plugins, better [[iPad compatibility|iPad-Compatibility]]
* **1.3.1** : finalization of [[$axel.filter object|Filter-API]] to register and write plugins
* 1.3.2 : implement full [[life cycle events|The-'event'-filter]]
* 1.3.x : $axel().load( xml_string | URL ) function to dynamically load XML data into a sub-tree
* 1.3.x : $axel().serialize function to serialize as XML a sub-tree extracted as a wrapped-set
* 1.3.x : [[Detachable-Menu]] visualization variant to render complex types inclusion by xt:use
* 1.3.y : improved [['select' plugin|Select-Plugin]] according to the [[selection requirements|Selection-Requirements]]
* 1.3.y : operational [['autocomplete' filter|Autocomplete]] and [['prefill' filter|Prefill]] according to the [[selection requirements|Selection-Requirements]]  

### To be planned

* extension of `<xt:use label="name"/>` to `<xt:use label="name.classname"/>` to support class name disjunction in templates targeted at HTML (e.g. documentation or specification template) 
* [[Rich-Text-Filter]] compatible with 'content' plugin to display menu with buttons for at least bold, italic, underscore and links 
* better [['photo'|Better-Photo]] upload plugin
* better [[repeater|Better-Repeat]] 
* 'hidden' filter to hide a field, 'constant' plugin to output constant data, both allow to implement hidden fields as in HTML forms
* removal of "string" plugin code and usage in test templates
* removal of "flow" feature (see [[deprecated features|Deprecated-Features]])
* [[JSON-Adapter]] to use JSON data to feed templates instead of XML
* [[JSON-Components]] support an alternative JSON syntax to declare XTiger components

### AXEL-FORMS

This project is currently a private repository. It will be moved soon to a public repository and could be directly integrated into AXEL. It extends AXEL with form-oriented plugins and with two new modules :

* $axel.binding : binding classes to set dynamic authoring constraints on documents
* $axel.command : command classes to easily create command buttons (e.g. "Save") to create editors

AXEL and AXEL-FORMS together allow to create form-based applications. It offers an alternative to XForms.

## AXEL components overview

**Synopsis** 

    <xt:use types="plugin" param="filter=name">prompt</xt:use>
    <xt:attribute types="plugin" param="filter=name">default</xt:attribute>

Try the [demonstration editor](http://ssire.github.com/axel/editor/editor.xhtml) to test most of these plugins and get some examples of use.

### Primitive editors (`types="plugin"`)

* 'text' : basic text entry field
* 'content' : browser's native text entry field [see [[commit|https://github.com/ssire/axel/commit/7c8c6543f8455ef14979663e86aafc982f4feb4a]]]
* 'select' : selection list 1 among n
* 'photo' : photo upload dialog
* 'file' : file (currently PDF) upload dialog [see [[commit|https://github.com/ssire/axel/commit/2a00a329dda3b35c67bab66e25fca2c148970208]] and [[commit|https://github.com/ssire/axel/commit/baadbf9afb7bb1b3400e0fae508025b74cfae03c]]]
* 'choice' : native HTML select / option field for forms [part of **AXEL-FORMS**]
* 'input' : native HTML input field for forms (input, checkbox, radio button) [part of **AXEL-FORMS**]

### Filters (`param="filter=name"`)

* [['date'|The-'date'-filter]] : calendar entry [see [[commit|https://github.com/ssire/axel/commit/8514934687610dbc035d0cdaa50e78d9ad3df344]]]
* 'wiki' : text formatting (bold, italics, verbatim, link)
* [['optional'|The-'optional'-filter]] : cancel XML output when content equals default content
* 'style' : turns input into live style commands applied to the document
* 'autocomplete' : turns input field into auto-complete field
* 'image' : interprets input as an image URL
* 'video' : interprets input as a YouTube video URL
* [['event'|The-'event'-filter]] : trigger editing life cycle events to attach Javascript callbacks

### Bindings (`data-binding="name"`) [part of **AXEL-FORMS**]

* [['interval'|The-'interval'-binding]] : constrain two dates to follow each other
* [['conditional'|The-'conditional'-binding]] : hide / show fields depending on other fields values
* [['unique'|Unique-Binding]] : uniqueness constraint
* [['regexp'|Regexp-Binding]] : regexp validation 
* [['blacklist'|Blacklist-Binding]] : excludes some values from input value space

### Commands (`data-command="name"`) [part of **AXEL-FORMS**]

* [['template'|The-'template'-command]] : in-place loading and transformation of an XTiger XML template (to create an editor)
* [['submit'|The-'submit'-command]] : classical form submission with an editor's content
* [['save'|The-'save'-command]] : create a button to save an editor's content to a server with XHR
* [['dump'|The-'dump'-command]] : create a button to dump an editor's content (to XML)
* [['reset'|The-'reset'-command]] : create a button to reset an editor's content to start editing a new document
* [['preview'|The-'preview'-command]] : create a button to preview an editor's content
* [['transform'|The-'transform'-command]] : applies an XSLT transformation to the editor's content and show the result to the user

## AXEL-FORMS roadmap

* 'list' plugin compatible with 'prefill' and 'autocomplete' filters (that seems to be redundant with the improved 'select' plugin in 1.3.y)
* [['import' binding|Transclusion]] to retrieve record data associated with a key from a database and fill some target group of fields with that data (e.g. selecting a contact person and filling its first name, last name and company)




