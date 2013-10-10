Starting with AXEL 1.3.3, if you include jQuery inside the web page invoking AXEL, the library will trigger the following categories of events. These events can be used to develop advanced functionalities such as computed values or live table of content (TOC) for instance.

### Events triggered by wrapped set API

The following events are triggered when using $axel functions to transform a template into an editor, or to load XML data into an editor. In all cases the event target is set to the wrapped set first node and the event callback function receives a second parameter corresponding to the wrapped set object.

* 'axel-editor-ready' : fired after a template has been successfully transformed into an editor using the `transform()` function
* 'axel-transform-error' : fired as an alternative to the previous event in case of failure
* 'axel-content-ready' : fired after XML content has been successfully loaded into an editor with the `load()` function 

**Synopsis** :

Web page embedding an editor :

    <div id="editor"/>

Javascript code :

    $('#editor').bind('axel-editor-ready', function (ev, ws ) { alert('editor ready !'); }
    $('#editor').transform(some template url);

### Events triggered by user actions to add or delete slices in a repetition

The following events are triggered by internal AXEL repeat object in response to use pressing the plus or minus button to add or delete a slice. In all cases the event target is the parent of the repeater and the event callback function receives a second parameter corresponding to the repeat object (currently it hasn't got any public API exposed yet).

* 'axel-add' : slice added
* 'axel-remove' : slice removed

**Synopsis** :

Web page embedding an editor :

    <ul id="list">
      <xt:repeat minOccurs="0" maxOccurs="*" label="List">
        <li><xt:use types="text" label="Item">click to edit an item</xt:use></li>
      </xt:repeat>
    </ul>

Javascript code :

    $('#list').bind('axel-add', 
      function (ev, repeat ) { 
        alert('Total number of items ' + $axel('#list').values().length 
      })

Both events are triggered after the action. Hence in case of 'axel-remove' the removed slice is no longer present in the DOM.

Note that these events are not triggered when slices are added or removed in consequence of loading XML data into the editor. They are only triggered as a consequence of a direct user action on the repeater.

### Events triggered with the help of a special 'event' filter

In addition to the above events, you can subscribe to input fields changes after direct user interaction by setting an 'event' filter on them and by listening to the following event :

* 'axel-update' : fired after user has edited a field configured to use the 'event' filter

Note that the event is not triggered when loading XML data into the editor. Also note that you must check if the plugin registers the 'event' filter to use it (by default this is the case of the 'text' plugin).

**Synopsis** :

XTiger XML template :

    <span id="number"><xt:use types="text" label="Number" param="filter=event">-</xt:use></span>

Javascript code :

    $('#number').bind('axel-update', function (ev, editor) { alert('You typed ' + editor.getData()); }

The event handler will receive the AXEL _primitive editor_ object (or plugin) as a second parameter.

### Future Work

The following events could be implemented at some point in the future :

* 'axel-cut' : slice has been removed from a repeater but kept for later reuse 
* 'axel-paste' : slice has been pasted into a repeater
* 'axel-show-slice' : slice becomes visible as a consequence of component type selection
* 'axel-hide-slice' : slice becomes hidden as a consequence of component type selection

Note that currently when changing a multiple choice component there is no 'axel-add' or 'axel-remove' event triggered.




