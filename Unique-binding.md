**SYNOPSIS**

Host : `data-binding="unique" data-variable="varname"`

Targets : `data-unique-item-for="varname"`

The host defines the scope (containment) for the targets ? 

The binding ensures that no two editors designed as targets share the same value. 

## Open issues

How to validate this binding before submitting ?

* binding could maje isValid() function of target editors to return false on error