Syntax proposition
----

To embed a generic HTML form `"input"` element within XTiger XML : 

    <xt:use types="input" param="type=(text|passowrd|checkbox|radio);[value=someValue];[name=someName];[class=cname]"/>

would generate a view :

    <input [class="cname"] type="text|password|checkbox|radio" [name="someName"]/>

## Variant

Syntactic sugar to "automatize" labelling :

    <xt:use id="uid" types="input" param="type=(text|password);placeholder=some\ text;[value=someValue];[name=someName];[class=cname]">Some label</xt:use>
    <xt:use id="uid" types="input" param="type=(checkbox|radio);[value=someValue];[name=someName];[class=cname]">Some label</xt:use>

Would generate :

    <label [class="cname (text|password)"] for="uid">Some label</label> <input id="uid" placeholder="some\ text" [class="cname"] type="text|password" [name="someName"]/>
    <input id="uid" [class="cname"] type="radio|checkbox" [name="someName"]/> <label [class="cname (radio|checkbox)"] for="uid">Some label</label>

**Note** : if the last form is used within an <xt:repeat> element, a unique _uid_ would be generated in each row (that's the reason why using it)

Eventually we may also consider : 

    <xt:use types="input" param="type=(text|password|checkbox|radio);[value=someValue];[name=someName];[class=cname]">Some label</xt:use>

Would generate :

    <label [class="cname"]><span class="(text|password) axel-label">Some label</span><input [class="cname"] type="text|password" [name="someName"]/></label>
    <label [class="cname"]><input [class="cname"] type="radio|checkbox" [name="someName"]/><span class="(text|password) axel-label">some label</span></label>

Text input
---

    <label class="label" for="name">Nom :</label><xt:use id="name" types="input" label="Name" param="type=text">entrez votre nom</xt:use>

XML output :

    <Name>entrez votre nom</Name>
    
Note that we suppose the _input_ plugin would copy the extra `id` attribute to support referencing from the _label_.

Radio buttons
---

    <p>Please indicate your method of payment:</p>
    <p>
      <xt:use types="t_payment_method" label="PaymentMethod"/>
    </p>
    <xt:component name="t_payment_method">
      <label><xt:use types="input" param="type=radio;name=payment_method;value=credit\ card;checked=true">Credit card</xt:use><br/>
      <label><xt:use types="input" param="type=radio;name=payment_method;value=debit\ card">Debit card</xt:use><br/>
      <label><xt:use types="input" param="type=radio;name=payment_method;value=money\ card">Money order</xt:use>
    </label>

XML output : 

    <PaymentMethod>credit card</PaymentMethod>
  
> ### Extension
>
> `<xt:attribute types="t_payment_method" name="PaymentMethod"/>`
>
>  Would generate:
>
> `<{current tag name} PaymentMethod="credit card">`

Insertion in a xt:repeat element
---

This introduces several issues :

* the named group of input elements with the same value must be scoped to a repeat row
* the optional id attribute copied from the xt:use must remain unique
* the optional for attribute of any label pointing to an id must be aligned with it

For the named group, the init method called to build the input element knows if it is copied from a repeat row by its last parameter. We suggest to extend the repeater API to be able to get the row index of the row beeing copied, and use that number to generate a unique named group.

Here are some suggestions for the id / for attributes replication :

* automatically wrap each repeated row inside a `<form>` (that's costly if it is done out of purpose, which suggest to add a parameter to the xt:repeat element to do so ?), note that it would also solve the named group issue
* by concatenating some unique generated key for each row to the id attribute (see above : this can be done in the init method called from the repeater), however it does not solve the issue of the alignment of the _for_ attribute
* bu using a specific syntax like <label for="foo$#">...<xt:use id="foo$#"> where "$#" would be replaced by the row index by the repeater (costly since the repeater has then to test all of its content while copying)

Check boxes
---

    <p>Please select your flavors:</p>
    <p>
      <xt:use types="t_flavors" label="Flavors"/>
    </p>
    <xt:component name="t_flavors">
      <label><xt:use types="input" label="Flavor" param="type=checkbox;name=flavor;value=strawberry;checked=true">strawberry</xt:use><br/>
      <label><xt:use types="input" label="Flavor" param="type=checkbox;name=flavor;value=vanilla">vanilla</xt:use><br/>
      <label><xt:use types="input" label="Flavor" param="type=checkbox;name=flavor;value=chocolate;checked=true">chocolate</xt:use>
    </label>

Would generate : 

    <Flavors>
      <Flavor>strawberry</Flavor>
      <Flavor>chocolate</Flavor>
    </Flavors>

### XML serialization

If checked 

* write value

If not checked

* do not write value 
* cancel current point with aLogger.discardNodeIfEmpty(); [same as `option=unset`]

### XML Loading 

* do not consume current point if its content (Flavor) does not match the HTML _value_ attribute (unset _checked_)
* consume the point if its content (Flavor) matches _value_ (set _checked_)

> Maybe we could adapt this to `<xt:attribute>` too
