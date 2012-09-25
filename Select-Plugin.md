## Planned evolutions

See the [[analysis of selection requirements|Selection-Requirements]] when no other page is specified.

### "model" parameter

Load data from external URL (see [[Option-list-format]]) discussion).

Could be based on a [[prefill device|Prefill]] to share code with the 'prefill' filter.

### "appearance", "cardinality" and "layout" parameters

* `appearance=native|compact|full`
* `cardinality=single|multiple`
* `layout=horizontal|vertical|columns`

`multiple` cardinality to be composed with _xlabel_ and _xvalue_ parameters.

### "keyacceleration" parameter

Filter list of options (single keyboard key).

### "xvalue" and "xlabel" parameters

Customize serialization format.

By defaut `xvalue=#text;xlabel=-`.

Note: this parameters may be used with the 'link' plugin and with 'autocomplete' and 'prefill' filters, share code at the mixin level if possible with flags passed to _$axel.plugin|filter.register_.





