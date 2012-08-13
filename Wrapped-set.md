jQuery-like wrapped set APi for AXEL

**Objective** : give access to AXEL primitive editors through a wrapped set in order to interact with primitive editors state

## Synopsis

Create an `$axel(selector)` function that returns the list of AXEL primitive editors enclosed in the document nodes targeted by _selector_.

Create an `event` filter that triggers some events related to the plugin life cycle as DOM generated events. The most obvious event is `axel-updated` each time the end user has edited the plugin data content.

## AXEL Wrapped Set API

Basically the wrapped set API can be aligned with the plugins API (to allow to call plugins methods on every element of the wrapped set and returns an accumulated result if methods are not limited to side effects).

For instance : 

* clear(boolean) : reset all editors to their default value
* text() : return concatenation of text content
* serialize(logger) : return the XML serialization of a wrapped set inside a DOMLogger
* load(data) : load fresh XML data into a wrapped set from a DOMDataSource

## Applications

* show a _reset_ link next to an input field that appears if and only if the field has been edited and that resets the field content to its default value (same idea extended to a reset button that resets a group of fields)

* create some dependencies between two input fields (for instance one field accepts only values greater than the previous one and reciprocally)

* dynamically compute a sum of values in a repeated row and displays that sum somewhere else


