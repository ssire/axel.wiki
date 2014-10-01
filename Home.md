AXEL is a Javascript library that turns document templates into XML authoring applications that run in the browser. Read the [[XTiger XML Specification|http://ssire.github.com/xtiger-xml-spec/]] to learn the document template syntax. Read the [[architecture overview|Architecture]] page to get an introduction to AXEL Javascript code organization. 

## AXEL Roadmap

### Current planning ([[latest version|http://ssire.github.com/axel]] number in bold)

* 1.3.0 : suppression of service API and services, introduction of [[$axel() wrapped set|Wrapped-set]] function, introduction of [['event' filter|The-'event'-filter]], finalization of [[$axel.plugin object|Plugin-API]]  to register and write plugins, better [[iPad compatibility|iPad-Compatibility]]
* 1.3.1 : finalization of [[$axel.filter object|Filter-API]] to register and write plugins
* 1.3.2 beta : removal of 'string' plugin and legacy code, better demonstration editor
* **1.3.2** : removal of flow features, $axel().transform( [URL] ) for 1 line editor generation, $axel().load( xml_string | URL ) function to dynamically (re)load XML data into a sub-tree, $axel().xml() function to serialize as XML a sub-tree extracted as a wrapped-set
* 1.3.3 : implement full [[life cycle events|AXEL-Life-Cycle-Events]]
* 1.3.4 : [[Detachable-Menu]] visualization variant to render complex types inclusion by xt:use
* 2.0 : integration of AXEL-FORMS with AXEL to maintain a single project

### Proposals

* [[deprecated features|Deprecated-Features]]
* extension of `<xt:use label="name"/>` to `<xt:use label="name.classname"/>` to support class name disjunction in templates targeted at HTML (e.g. documentation or specification template) 
* [[Rich-Text-Filter]] compatible with 'content' plugin to display menu with buttons for at least bold, italic, underscore and links 
* better [['photo'|Better-Photo]] upload plugin
* better [[repeater|Better-Repeat]] 
* 'hidden' filter to hide a field, 'constant' plugin to output constant data, both allow to implement hidden fields as in HTML forms
* [[JSON-Adapter]] to use JSON data to feed templates instead of XML
* [[JSON-Components]] support an alternative JSON syntax to declare XTiger components
* support `<xt:import src="url"/>` tag to import XTiger libraries as per the original [XTiger specification](http://www.w3.org/Amaya/Templates/XTiger-spec.html#L1373)
* support `<xt:model id="name">` to embed XML data islands directly within the page, one island could be use to initialize the template with data (to avoid a separate HTTP request) other islands could be use to initialize some selection lists (as an extension we could support `<xt:model id="name" src="url"/>` to group external dependencies at the top of a template)
* improved [['select' plugin|Select-Plugin]] according to the [[selection requirements|Selection-Requirements]]
* [['autocomplete' filter|Autocomplete]] and [['prefill' filter|Prefill]] according to the [[selection requirements|Selection-Requirements]]  

### Related Projects

See [AXEL-FORMS repository](https://github.com/ssire/axel-forms/wiki) to create form-oriented user interfaces with AXEL.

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
* [['file'|The-'file'-plugin]] : file upload dialog [see [[commit|https://github.com/ssire/axel/commit/2a00a329dda3b35c67bab66e25fca2c148970208]] and [[commit|https://github.com/ssire/axel/commit/baadbf9afb7bb1b3400e0fae508025b74cfae03c]]]
* 'choice', 'input' : see [AXEL-FORMS](https://github.com/ssire/axel-forms/wiki)

### Filters (`param="filter=name"`)

* [['date'|The-'date'-filter]] : calendar entry [see [[commit|https://github.com/ssire/axel/commit/8514934687610dbc035d0cdaa50e78d9ad3df344]]]
* 'wiki' : text formatting (bold, italics, verbatim, link)
* [['optional'|The-'optional'-filter]] : cancel XML output when content equals default content
* 'style' : turns input into live style commands applied to the document
* 'autocomplete' : turns input field into auto-complete field
* 'image' : interprets input as an image URL
* 'video' : interprets input as a YouTube video URL
* [['event'|AXEL-Life-Cycle-Events]] : trigger editing life cycle events to attach Javascript callbacks

### Bindings or Commands

see [AXEL-FORMS](https://github.com/ssire/axel-forms/wiki)



