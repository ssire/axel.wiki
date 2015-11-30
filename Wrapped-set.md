jQuery-like wrapped set APi for AXEL

**Objective** : give access to AXEL primitive editors through a wrapped set in order to interact with primitive editors

## Synopsis

The `$axel(selector)` function returns a list of wrapped AXEL primitive editors enclosed in the document nodes targeted by _selector_. You MUST include jQuery (otherwise you can only call `$axel(nodes)`.

XHTML Document with embedded XTiger XML instructions :
   
    <div id="editor">
      <p>
        <xt:use types="text" label="Text">Hello</xt:use>
        <xt:use types="text" label="Text">World</xt:use>
      </p>
    </div>

Javascript Console :

    >>> $axel('#editor').transform()
    >>> $axel('#editor').xml()
    "<data>
      <Text>Hello</Text>
      <Text>World</Text>
    </data>
    "
    >>> $axel('#editor').text()
    "Hello World"
 
## AXEL Wrapped Set API

### Done (AXEL 1.3.2)

* `$axel( selector )` : defines an AXEL wrapped set
* `$axel( selector, boolean )` : defines an AXEL wrapped set, if _boolean_ is true the wrapped set will also include the unset optional repeated slices (i.e. when minOccurs is 0 in a repeat and it's current number of active slices is 0)

#### Global settings

* `$axel.setup( hash )` : defines general settings (option, value) pairs

List of options :

* `bundlesPath` : path to the AXEL bundles path
* `tabGroupNavigation` (true|false) : enable tab group navigation in editors

#### The `transform` function 

This is a single node node-set function (the node-set defaults to the first node in the set). It turns a DOM node (and its descendants) into an editor. **You can use the _transform_ function to maintain several editors within a single web page**. It returns an AXEL wrapped set so it can be chained with multiple nodes node-set functions below.

* `transform()` : generates the editor defined (in-place) in the first node in the set, this can be called only once on a given editor  
* `transform( url )` : loads the XTiger XML template at _url_ then generate the corresponding editor inside the first node in the set (replaces all it's content)

The `transform` function call will terminate by triggering a non bubbling event both on the editor's host (first wrapped set element holding an editor) and on the document object (_using jQuery triggerHandler_) : 

* `'axel-editor-ready'` event in case of successful transformation
* `'axel-transform-error'` event in case of failure 

You can use these events for instance to enable / disable command buttons while generating an editor. Note that by default errors are reported to the user by means of an alert function call. This is the default behavior of the `$axel.error` function which can be overloaded (see `core/wrapper.js` line 65).

#### Multiples node node-set functions 

Pre-condition: the node set MUST cover at least partially an editor

* `load( source )` : loads the source XML into the wrapped set; source may be either a string containing XML or the url of an XML document which is downloaded first; note that the source MUST represent a valid XML tree, currently the root tag name has no importance (ultimately it should match the document root node in the case the wrapped set is a single node transformed with _transform_)
* `xml()` : returns the XML serialization (as an indented string) of the wrapped set, currently the root tag name is _data_ (ultimately it should match the document root node  in the case the wrapped set is a single node transformed with _transform_)
* `length()` : returns the size of the wrapped set (number of wrapped primitive editors)
* `get( rank )` : returns the primitive editor at _rank_ index (starting from 0) in the wrapped set
* `clear( boolean )` : resets all primitive editors to their default content value; set their state to _unset_ if they are optional and optional boolean parameter is true
* `text()` : returns the concatenation of text content of all primitive editors in the set
* `values()` : returns an array containing the individual text content of all primitive editors into the set
* `configure( option, value )` : sets a value for the given option of all the primitive editors into the set
* `update( data )` : sets the content of all the primitive editors into the set to data, pre-condition: only compatible with primitive editors implementing a function _update_
* `apply( func, boolean )` : applies function _func_ to every primitive editor (or primitive editor handle if _boolean_ is set to true) in the set, the primitive editor (or primitive editor handler) is passed as the unique parameter to the function (FIXME: rename it _each_ ?) 

The `load` function call will terminate by triggering a non bubbling event both on the editor's host (first wrapped set element holding an editor) and on the document object (_using jQuery triggerHandler_) : 

* `'axel-content-ready'` event in case of successful load
* `'axel-load-error'` event in case of failure (at that moment only in _devel_ branch)

You can use these events for instance to enable / disable command buttons while loading content inside an editor. Note that by default errors are reported to the user by means of an alert function call. This is the default behavior of the `$axel.error` function which can be overloaded (see `core/wrapper.js` line 65).

### In progress

You can set an `event` filter on a plugin to trigger some events related to the plugin life cycle as DOM generated events. One such event is `axel-updated` each time the end user has edited the plugin data content. This can be used to subscribe to primitive editor life cycle events.

* `bind( name, handler )` : binds an event handler to a _name_ event (e.g. `axel-update`)

Note: currently you can directly user jQuery's bind function to subscribe to the handle or to a handle's ancestor of the primitive editor you want to listen to.

## Applications

* show a _reset_ link next to an input field that appears if and only if the field has been edited and that resets the field content to its default value (same idea extended to a reset button that resets a group of fields)

* create some dependencies between two input fields (for instance one field accepts only values greater than the previous one and reciprocally)

* dynamically compute a sum of values in a repeated row and displays that sum somewhere else

