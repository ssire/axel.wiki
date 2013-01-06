The 'event' filter will trigger editing life cycle events when editing the primitive editor it applies to. The events bubble up from the editor's handle.

You MUST include jQUery into your page to use the filter.

## Life cycle events

Done :

* 'axel-update' : editor's content has been changed to something new as a consequence of direct user input

To be done :

* 'axel-duplicate' : editor has been created as a consequence of a new slice creation (user clicked + or XML data was loaded - to be decided -)
* 'axel-paste' : editor has been pasted
* 'axel-cut' : editor has been removed from the tree but kept for later reuse 
* 'axel-remove' : editor has been definitively removed from DOM tree

To be fully specified and implemented :

* 'axel-load' : editor's content has been changed as a consequence of loading XML data
* 'axel-ready' : a template has been transformed its DOM is available into the page
* 'axel-show-slice' : editor has been displayed as a consequence of component type selection
* 'axel-hide-slice' : editor has been hidden as a consequence of component type selection

## Implementation

'axel-update' and 'axel-load' can be triggered from the corresponding update and onLoad methods.

The 'axel-cut', 'axel-paste' and 'axel-remove' events can be triggered from the repeater if it finds the primitive editor has the 'event' filter on it.

The 'axel-ready' event should be called only after the template has been fully transformed and the document DOM is complete ? 

## Opened Issues

What is the origin for the 'axel-ready' and 'axel-load' events ? It could be emitted by a global $axel.form object ? But how to deal with multiple forms inside a page ?

For 'axel-ready', a solution is to define an `$axel.forms[doc].name` to get the form loaded in document _doc_ inside a fragment with id _name_ (resp `$axel.forms[doc][nb]` to enumerate them).

For 'axel-load' an alternative is to trigger the event on every primitive editor with an 'event' filter, but this will be very costly since the event bubbles up ? If we take this variant, do we need to emit both an 'axel-duplicate' and 'axel-load' event when duplication is caused by loading XML data ?

Should 'axel-show-slice' follow 'axel-duplicate' ?

Should 'axel-hide-slice' precedes 'axel-remove' ?

## Synopsis

XTiger XML tempalate :

    <span id="number"><xt:use types="text" label="Number" param="filter=event">-</xt:use></span>

Javascript code :

    $('#number').bind('axel-update', function (ev, editor) { alert('You typed ' + editor.getData()); }

The event handler will receive the AXEL _editor_ object as a second parameter.





