Prefill to :

* load a list of options for a 'select' plugin asynchronously
* load a list of options for a 'prefill' filter asynchronously

Two new components : 'prefill' device and 'prefill' filter

## The 'prefill' device

* fetch and decode list of options at some URL. Give feedback when available or error.
* multiple syntax support ? (JSON XML)
* cache mechanism ? (in case several plugins use same data)

## The 'prefill' filter

Facade to the 'prefill' device to be attached to a 'text' or 'input' plugin.
