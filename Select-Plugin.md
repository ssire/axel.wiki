## Planned evolutions

See the [[analysis of selection requirements|Selection-Requirements]] when no other page is specified.

### Other ComboBox integration

_NOTE: we have started to experiment this with the "choice" plugin in AXEL-FORMS_

Many jQuery / Bootstrap / etc. plugins for various ComboBox.

Each could be integrated as a filter (e.g. `filter=select2`)

Candidates :

* [bootstrap-select](https://github.com/silviomoreto/bootstrap-select)
* [select2](http://ivaynberg.github.io/select2/)
* [chosen](http://harvesthq.github.io/chosen/)
* [jquery multiple select](http://wenzhixin.net.cn/p/multiple-select/)

Requested features :

* typeahead for large data set
* accessibility (at least compatible with keyboard selection and tab navigation)
* single option or multiple options selection
* multiple selections at once (once the popup opened it should be possible to select/unselect several options)
* empty selection with placeholder (possibility to have a state w/o any selection)

### XForms equivalent of "appearance", "cardinality" and "layout" parameters

* `appearance=native|compact|full`
* `cardinality=single|multiple`
* `layout=horizontal|vertical|columns`

`multiple` cardinality to be composed with _xlabel_ and _xvalue_ parameters.

### "typeahead" parameter

Filter list of options with keyboard input for long lists of options

### "xvalue" and "xlabel" parameters

Customize serialization format:

* `xvalue` parameter to define where to send the value of the option(s)
* `xlabel` parameter to define where to send the label of the option(s)

By defaut `xvalue=#text` and `xlabel` is undefined which means serialize the option value to text and forget the option label.

Note: this parameters may be used with the 'link' plugin and with 'autocomplete' and 'prefill' filters, share code at the mixin level if possible with flags passed to _$axel.plugin|filter.register_.

### "model" parameter

_NOTE: this is less a priority since it is also feasible to dynamically generate parts of the XTiger XML template using any templating system and fill values and i18n attributes up to 65KB of text which is fair enough for most list of options_

Load data from external URL (see [[Option-list-format]]) discussion).

Could be based on a [[prefill device|Prefill]] to share code with the 'prefill' filter.





