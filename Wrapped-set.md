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

#### Single node node-set functions (defaults to the first node in the set)

All these functions allow to manipulate an editor object associated with a DOM node (and its descendants), it is the `transform` function that creates it. They all return a wrapped set of the primitive editors into the editor so they can be chained with multiple nodes node-set functions below. In particular **you can use these functions to maintain several editors within a single web page**.

* `transform()` : generates the editor defined (in-place) in the first node in the set, this can be called only once on a given editor  
* `transform( url )` : loads the XTiger XML template at _url_ then generate the corresponding editor inside the first node in the set (replaces all it's content)
* `load( source )` : loads the source XML into the editor in the first node in the set; source may be either a string containing XML or the url of an XML document which is downloaded first
* `xml()` : returns the XML serialization (as an indented string) of the content of the editor in the first node in the set

#### Multiples node node-set functions 

Pre-condition: the node set MUST cover at least partially an editor

* `length()` : returns the size of the wrapped set (number of wrapped primitive editors)
* `get( rank )` : returns the primitive editor at _rank_ index (starting from 0) in the wrapped set
* `clear( boolean )` : resets all primitive editors to their default content value; set their state to _unset_ if they are optional and optional boolean parameter is true
* `text()` : returns the concatenation of text content of all primitive editors in the set
* `values()` : returns an array containing the individual text content of all primitive editors into the set
* `configure( option, value )` : sets a value for the given option of all the primitive editors into the set
* `update( data )` : sets the content of all the primitive editors into the set to data, pre-condition: only compatible with primitive editors implementing a function _update_
* `apply( func, boolean )` : applies function _func_ to every primitive editor (or primitive editor handle if _boolean_ is set to true) in the set, the primitive editor (or primitive editor handler) is passed as the unique parameter to the function (FIXME: rename it _each_ ?) 

### In progress

You can set an `event` filter on a plugin to trigger some events related to the plugin life cycle as DOM generated events. One such event is `axel-updated` each time the end user has edited the plugin data content. This can be used to subscribe to primitive editor life cycle events.

* `bind( name, handler )` : binds an event handler to a _name_ event (e.g. `axel-update`)

Note: currently you can directly user jQuery's bind function to subscribe to the handle or to a handle's ancestor of the primitive editor you want to listen to.

## Applications

* show a _reset_ link next to an input field that appears if and only if the field has been edited and that resets the field content to its default value (same idea extended to a reset button that resets a group of fields)

* create some dependencies between two input fields (for instance one field accepts only values greater than the previous one and reciprocally)

* dynamically compute a sum of values in a repeated row and displays that sum somewhere else


