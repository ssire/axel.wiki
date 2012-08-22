The 'optional' filter allows to cancel a primitive editor output and to clear the current XML target element from the output if it hasn't been edited by the user (i.e. it's model data is still the default value).

This filter is compatible with the 'text' plugin and the 'input' plugin

## Synopsis

    <xt:use types="text" label="Number" param="filter=optional">-</xt:use>

will output `<Number>something</Number>` in case the user has changed the content model to something different than "-" (default content), or will output nothing if it is still equal to "-".

##Note

Using the 'optional' filter is different than setting `option="set|unset"` on a compatible primitive editor field. In the second case, the user interface shows a check box that is not shown with the 'optional' filter.