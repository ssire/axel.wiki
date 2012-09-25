## Activity infos

> **Objective** :  finalize a filter API to create Javascript filters

> **Status** : IN PROGRESS

> **Note** : to be exposed as _$axel.filter_

## Discussion

### Filter parameters

Each filter extends its attached plugin instance. Each filter define some parameters with default values, where to store these default values ?

That would be nice to declare them while registering the filter as for _$axel.plugin.register) :

    $axel.filter.register('name', { default parameters }, FilterMixinCode )

### Where to attach filter ? To plugin class or to plugin instance ?

The association between a filter and a plugin class must be declare somewhere. This can be done explicitely, for instance to attach filter 'filter' to plugin 'plugin' :
 
    $axel.filter.applyTo( { 'filter' : 'plugin' } )

Current approach defines a filter as a mixin. The mixin is applied to each plugin instance by extending the _this_ object. A potential optimization would be to apply the mixin to the plugin instance prototype. That woul require to generate a plugin class for each plugin declaration in a template which is currently not the case since there is a plugin class for each document.


