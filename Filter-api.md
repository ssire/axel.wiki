## Activity infos

> **Objective** :  finalize a filter API to create Javascript filters

> **Status** : AVAILABLE as _$axel.filter_ object, since AXEL 1.3.1 (see final [[documentation|http://ssire.github.com/axel/docs/howto-filters.html]])

> **Note** : to be exposed as _$axel.filter_

## Discussion

### Filter parameters

Each filter extends its attached plugin instance. Each filter define some parameters with default values, where to store these default values ?

That would be nice to declare them while registering the filter as for _$axel.plugin.register_) :

    $axel.filter.register('name', { default parameters }, FilterMixinCode )

### Where to attach filter ? To plugin class or to plugin instance ?

The association between a filter and a plugin class must be declare somewhere. This can be done explicitely, for instance to attach filter 'filter' to plugin 'plugin' :
 
    $axel.filter.applyTo( { 'filter' : 'plugin' } )

The filter mixin is applied to the plugin instance prototype. Consequently there is a plugin instance prototype for each combination of plugin type and filter chain. This is the most memory occupation optimum solution.


