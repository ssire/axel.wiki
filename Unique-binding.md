**SYNOPSIS**

Host : `data-binding="unique" data-variable="varname"`

Targets : `data-unique-set="varname"`

The host defines the scope (containment) for the targets ? 

The binding ensures that no two editors designed as targets share the same value. 

## Open issues

How to validate this binding before submitting ?

* binding could call setValid() function of target editors to return false on error
* submission action would collate isValid() flags from editors