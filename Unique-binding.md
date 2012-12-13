**SYNOPSIS**

Host(s) : `data-binding="unique" data-variable="varname" [data-unique-scope="selector"]`

The `data-binding` must be declared on each editor to be included in a set (this is a **uniqueness constraint**). It will check that every editor has a value different than the others. 

The set is composed of all the editors hosting a unique binding sharing the same key.

When `data-unique-scope` is defined the set is restricted to editors located under a common root identified by the selector. The common root is the first ancestor of each editor matching the selector. The selector expression for each editor host should point to the same common root. This mechanism allows to declare repeated unique sets.

The unique binding extends the host editor with an _isValid_ function that returns true if the editor's value is unique. It can be used to validate a form before submission.

## Opened Issues

Track axel-cut, axel-pasted and axel-removed events (see the ['event' filter](The-%27event%27-filter)) to dynamically maintain the uniqueness constraint.