Candidate requirements for a new 'list' plugin (to select items in a list of options) : 

- support several appearances (link XForms) : full (radio buttons rack), compact (HTML select), or minimal (?), eventually if built as an extension of the actual 'select' plugin, support its actual appearance (native appearance ?)
- supports two modes : single selection or multiple selection 
- supports a 'datalist_URL' to get the options from a web service
- supports keyboard accelerator to filter out options in a long list
- supports HTML syntax for initialization

The last point would allow : 

    <xt:use types="list" label="Flavor">
      <option>strawberry</option>
      <option checked="true">vanilla</option>
      <option>chocolate</option>
    </xt:use>

instead of :

    <xt:use types="list" label="Flavor" values="strawberry vanilla chocolate">vanilla</xt:use>

## Issues 

- how to serialize multiple selections (space separated list of choices like in XForms ?)

## Implementation

*Appearance* : each appearance implemented with a new device ? 




