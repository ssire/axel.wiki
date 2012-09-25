## Activity infos

> **Objective** : finalize a plugin API to create Javascript plugins (aka primitive editors) for AXEL

> **Status** : AVAILABLE as _$axel.plugin_ object, since AXEL 1.3.0 (see final [[documentation|http://ssire.github.com/axel/docs/howto-plugins.html]])

> **Note** : _$axel.plugin.register_ is inspired by Mozilla's [[x-tag|http://mozilla.github.com/x-tag/]] project

> **Todo** : finalize event life cycle (se also the [['event'|The-'event'-filter]] filter)

## Discussion

Anatomy of a plugin :

* standard methods called from the AXEL engine (see Life cycle)
* private methods and data depending on its nature (e.g. input device management if the plugin uses shared or private devices)
* standard event handlers called from the AXEL engine (if we define an event based life cycle)

In addition the plugin may use some AXEL services provided by the engine, such as :

* unique identifier
* parameter handling (parsing, initialization with default values, getting value)
* option attribute handling (optionality)
* filter association 

The current implementation dynamically creates the plugin class when registering the plugin with :

    $axel.plugin.register('name',  { flags }, { default parameters }, GeneratorFunction, PluginMixinCode)

NOTE: an variant would be to dynamically create a plugin class for each plugin insertion in the template document; that would allow for instance to share the parameter values at the class level (the _prototype_ object) instead of the instance level (the _this_ object) to have a lower memory footprint.

## Life cycle

Plugin instances are created/destroyed at specific time :

* initial template transformation : generator function, _onInit_
* creation of a new slice in a repeater (user interaction with repeat editor) : _onInit_ with an ultimate  _aRepeater_ argument
* creation of a new slice by loading XML data (AXEL engine : data loader) : _onInit_ with an ultimate  _aRepeater_ argument
* destruction of a slice in a repeater (user interaction with repeat editor) : TO BE DONE
* destruction of a slice by loading XML data : NOT IMPLEMENTED (that would allow to reload data several times with the same transformed template)

In addition, some standard plugin methods are called when :

* loading new XML data : _onLoad_
* serializing current XML data : _onSave_
* user activation (switch from static view to edit view, same as focusing) : it is up to each plugin to set event callbacks in its _onAwake_ function
* user input validation : it is currently up to each plugin, we recommend defining an _update_ method

It is important to filter user input validation through standard methods to support the creation of filters to extend plugins.

## Event based life cycle

There is not currently a true event base life cycle. 

Before 1.3.0 :

* repeat editor calls a 'duplicate' method if a plugin instance is instanciated and it defines a _duplicate_ method
* repeat editor calls a 'remove' method is a plugin instance is destructed and it defines a _remove_ method

The duplicate method is not really necessary, as the _onInit_ method has a special _aRepeater_ ultimate parameter when called after a slice duplication.

Most plugin implementations do not need to track these life cycle _events_. However these could be useful for certain plugins or filters (e.g. include table of content management).

Suggestions : 

* standardize _onDuplicate_, _onRemove_ methods in plugin Life Cycle ?
* trigger some axel-duplicate, axel-remove custom DOM events instead ?

If triggering event then what is the best strategy :

1. always trigger events ?
2. define a parameter on the xt:repeat element to only selectively trigger events
3. same as 2 but using the notion of a repeat filter class (so we can imagine more filters for repeat editors in the future) ? 

As an illustration of scenario 2, we could write :

    <xt:repeat minOccurs="0" maxOccurs="*" label="Section" param="events=duplicate remove">

As an illustration of scenario 3, we could write :

    <xt:repeat minOccurs="0" maxOccurs="*" label="Section" param="filter=event;event_conditions=duplicate remove">

There are potentially other interesting events in template document life cycle :

* 'ready' to be called once the template has been transformed
* 'loaded' to be called once some data has been loaded 

The 'ready' event could be used to allow plugins to download additional initialization data.

The 'loaded' event could be used to manage table of contents.

