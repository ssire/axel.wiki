jQuery-like wrapped set APi for AXEL

**Objective** : give access to AXEL primitive editors through a wrapped set in order to interact with primitive editors state

## Synopsis

Create a `$_axel_ws(selector)` function that returns the list of AXEL primitive editors enclosed in the document nodes targeted by _selector_.

## AXEL Wrapped Set API

Basically the wrapped set API can be aligned with the plugins API (to allow to call plugins methods on every element of the wrapped set and returns an accumulated result if methods are not limited to side effects).

For instance : 

* clear(boolean) : reset all editors to their default value
*  text() : return concatenation of text content
