AXEL early documentation and development plan

Read the [[XTiger XML Specification|http://ssire.github.com/xtiger-xml-spec/]] to get an overview of AXEL document template syntax. Note that the specification will be updated soon to reflect latest additions.

## Documentation

**Synopsis** : `<xt:use types="plugin" param="filter=name">prompt</xt:use>`

### Primitive editors (`types="plugin"`)

* 'text' : basic text entry field
* 'content' : browser's native text entry field [see [[commit|https://github.com/ssire/axel/commit/7c8c6543f8455ef14979663e86aafc982f4feb4a]]]
* 'select' : selection list 1 among n
* 'photo' : photo upload dialog
* 'file' : file (currently PDF) upload dialog [see [[commit|https://github.com/ssire/axel/commit/2a00a329dda3b35c67bab66e25fca2c148970208]] and [[commit|https://github.com/ssire/axel/commit/baadbf9afb7bb1b3400e0fae508025b74cfae03c]]]
* 'input' : native HTML input field for forms (input, checkbox, radio button) [**external AXEL-FORMS repos**]

### Filters (`param="filter=name"`)

* [['date'|The-'date'-filter]] : calendar entry [see [[commit|https://github.com/ssire/axel/commit/8514934687610dbc035d0cdaa50e78d9ad3df344]]]
* 'wiki' : text formatting (bold, italics, verbatim, link)
* [['optional'|The-'optional'-filter]] : cancel XML output when content equals default content
* 'style' : turns input into live style commands applied to the document
* 'autocomplete' : turns input field into auto-complete field
* 'image' : interprets input as an image URL
* 'video' : interprets input as a YouTube video URL
* [['event'|The-'event'-filter]] : trigger editing life cycle events to attach Javascript callbacks

### Bindings (`data-binding="name"`) [**external AXEL-FORMS repos**]

* [['interval'|The-'interval'-binding]] : constrain two dates to follow each other
* [['conditional'|The-'conditional'-binding]] : constrain some fields to depend on the value of another field

## In progress

* group generic helper functions into a global **$axel** [wrapper object](Wrapped-set)
* [[deprecated features|Deprecated-Features]] to make the library more lightweight and simpler to grasp
* 'select' plugin with a [[data model|Ajax-List-Model]] parameter to initialize the list of options from an external url
* [[iPad compatibility|iPad-Compatibility]] to improve user experience on iPad

## Planned (but not started)

* 'hidden' plugin (or filter?) to output constant hidden data like in HTML forms
* better [[repeater|Better-Repeat]] 
* better [['photo'|Better-Photo]] upload plugin
* final [[Plugin-API]] (_$axel.plugin.register_, taking inspiration from [[x-tag|http://mozilla.github.com/x-tag/]])
* final filter API (_$axel.filter.register_)
* [[Rich-Text-Filter]] compatible with 'content' plugin to display menu with buttons for at least bold, italic, underscore and links 
* [[Detachable-Menu]] visualization variant to render complex types inclusion by xt:use
* [[JSON-Adapter]] to use JSON data to feed templates instead of XML
* [[JSON-Components]] support an alternative JSON syntax to declare XTiger components
* migration of the AXEL officiel web site to Git Hub (via gh-pages branch to generate axel.github.com)

