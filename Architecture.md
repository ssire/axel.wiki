Developers that want to integrate document templates into their application must use the `xtiger.util` object. It gives access to high level functionalities to transform a template into an editor, to copy that editor into a web page and to load and save XML data from/to the editor. This is explained in the [tutorial](http://ssire.github.com/axel/examples/tutorial/tutorial.xhtml). Note that we are also developping a declarative API to access the same functionalities using microformat instructions as part of an **external AXEL-FORMS project**.

Developers that want to extend AXEL must use the `$axel` object :

- `$axel.plugin` : module that manages plugins (registration)
- `$axel.filter` : module that manages filters (registration)
- `$axel.binding` : module that manages bindings (registration) (see [AXEL-FORMS](https://github.com/ssire/axel-forms/wiki))
- `$axel.command` : module that manages commands (registration) (see [AXEL-FORMS](https://github.com/ssire/axel-forms/wiki))

Each module is also reflected in the source code tree as a `src/{name}` folder where _name_ is the module name.

## The plugin module

Each plugin has to register to the `$axel.plugin` with a unique identifier as explained in the [plugin documentation](http://ssire.github.com/axel/docs/howto-plugins.html). You can get the list of registered plugins with `$axel.plugin.list()`.

## The filter module

Each filter has to register to the `$axel.filter` with a unique identifier as explained in the [filter documentation](http://ssire.github.com/axel/docs/howto-filters.html). You can get the list of registered plugins with `$axel.filter.list()`.

## The wrapped set

In addition, the `$axel` object is also a function that takes a selector and returns a [[wrapped set|Wrapped-set]] object. This is similar to the jQuery wrapped set object, but it gives access to a list of wrapped primitive editors in the scope of the selector instead of wrapped DOM elements. The wrapped set can be used to access the current field's values, or to change their state.

This is a convenient way for developing external extensions. For instance the `binding` module available in AXEL-FORMS that implements contraints on editing fields. It is built on top of the wrapped set function and of the [['event' filter|The 'event' filter]]. The later filter triggers constraints validation when a field is updated.





