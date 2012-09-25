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

The choice is to dynamically create the plugin klass when refistering the plugin with :

    $axel.plugin.register('name',  { flags }, { default parameters }, GeneratorFunction, PluginMixinCode)

## Life cycle

Plugin instances are created/destroyed at specific time :

* initial template transformation : generator function, _onInit_, _onAwake_
* creation of a new slice in a repeater (user interaction with repeat editor) : _onInit_ with an ultimate  _aRepeater_ argument, _onAwake_
* creation of a new slice by loading XML data (AXEL engine : data loader) : same as above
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

Currently :

* repeat editor calls a 'duplicate' method if a plugin instance is instanciated and it defines a _duplicate_ method
* repeat editor calls a 'remove' method is a plugin instance is destructed and it defines a _remove_ method

We could consider some other events :

* 'ready' to be called once the template has been transformed
* 'loaded' to be called once some data has been loaded 

The 'ready' event could be used to allow plugins to download additional initialization data.

The 'loaded' event could be used to manage table of contents.

