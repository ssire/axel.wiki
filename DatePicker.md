Date picker design
==================

This is a feature request for AXEL

Synopsis
--------

    <xt:use types="date" label="Opening"/>default content</xt/use>

**Document view**

It should display the date corresponding to default content if it is a date, or the default content string otherwise (assumed to be a hint such as "click to edit the date"). 

It may display a small calendar icon next to the date/hint string for improved affordance.

**Editing view**

It should display a date picker in a poup window

**Serialization**

With no user input and default content, it should serialize nothing. Hence the example above would result in `<Opening/>` (because of the *label* attribute which is independent of the plugin).

Once user has selected a date, it could be serialized as:    

    <Opening>
        <Day>1</Day>
        <Month>10</Month>
        <Year>2011</Year>
    </Opening>

Opened issues
-------------

* How to format the date string in default content ? 
* How to format the date string in document view ?
* How to format the date in XML ? (synopsis is just a possibility)
* Is it worth to accept several formats and how to parameterize the date formats
    * with the *param* attribute ?
    * with the default content string ?
    * seems to be worth at least in document view for i18n purposes
    
Note that localizing date display in the document view may belong to a more generic class of problem which is to make a template/AXEL aware of the user's language while editing and/or to make a template localized for a specific language input. This will require it own study (FIXME: create Page).

First we need to study standard date representations as strings and/or XML...

User Interface
--------------    

The date picker could be implemented as a **lens** so that it wraps the document view of the date to edit. But this is not mandatory, it can also be a simple popup displayed when clicking the calendar icon.

It can be implemented either as a *plugin* or as a *filter*.

The *filter* variant would allow to support keyboard text entry in case the user prefers it (hybrid input).  

Extensions
----------

**Single (or multiple) periods picker**

To select a range of date (contiguous).

**Repeated date picker**

To select repeated dates in time (see iCal's for instance).

Date picker library selection
-----------------------------

* must be open source
* must be compatible with LGPLv2.1 (e.g. MIT, other LGPL)
* must have small footprint (i.e. not require to ember an entire Javascript framework)