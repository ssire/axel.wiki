The 'event' filter will trigger editing life cycle events when editing the primitive editor it applies to. The events bubble up from the editor's handle.

You MUST include jQUery into your page to use the filter.

## Life cycle events

Done :

* 'axel-update' : editor's content has been changed to something new as a consequence of direct user input

To be done :

* 'axel-load' : editor's content has been changed as a consequence of loading XML data
* 'axel-cut' : editor has been removed from the tree but kept for later reuse 
* 'axel-paste' : editor has been pasted
* 'axel-delete' : editor has been definitively deleted
* 'axel-ready' : editor has been created and its DOM is inserted into the document

## Implementation

'axel-update' and 'axel-load' can be triggered from the corresponding update and onLoad methods.

The 'axel-cut', 'axel-paste' and 'axel-delete' events could be directly triggered from the repeater if it finds the primitive editor has the 'event' filter on it.

The 'axel-ready' event should be called only after the template has been fully transformed and the document DOM is complete ? When the editor is instantiated just before loading XML data (slice duplication), do we need to send an 'axel-ready' event (in that case the 'axel-load' event could be sufficient) ?

## Synopsis

XTiger XML tempalate :

    <span id="number"><xt:use types="text" label="Number" param="filter=event">-</xt:use></span>

Javascript code :

    $('#number').bind('axel-update', function (ev, editor) { alert('You typed ' + editor.getData()); }

The event handler will receive the AXEL _editor_ object as a second parameter.





