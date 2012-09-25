Autocomplete to dynamically refresh list of options shown by an 'autocomplete' filter.

Two new components : 'autocomplete' device and 'autocomplete' filter

## The 'autocomplete' device

* fetch and decode list of options at some URL. Give feedback when available or error.
* JSON syntax 
* cache mechanism (to avoid server overload)

## The 'autocomplete' filter

Facade to the 'autocomplete' device to be attached to a 'text' or 'input' plugin.

Find best policy to trigger the device.