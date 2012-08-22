The 'event' filter will trigger editing life cycle events when editing the primitive editor it applies to. The events bubble up from the editor's handle.

You MUST include jQUery into your page to use the filter.

## Life cycle events

* 'axel-update' : fired once the editor's content has been changed to something new

## Synopsis

XTiger XML tempalate :

    <span id="number"><xt:use types="text" label="Number" param="filter=event">-</xt:use></span>

Javascript code :

    $('#number').bind('axel-update', function (ev, editor) { alert('You typed ' + editor.getData()); }

The event handler will receive the AXEL _editor_ object as a second parameter.





