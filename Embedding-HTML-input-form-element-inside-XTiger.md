Syntax proposition
----

To embed a generic HTML form `"input"` element within XTiger XML : 

    <xt:use types="input" param="key1=value;key2=value"/>

where _key1_, _key2_ etc. are some normal _input_ HTML parameter

Text input
---

    <label class="label" for="name">Nom :</label><xt:use id="name" types="input" label="Name" param="type=text">entrez votre nom</xt:use>

Would generate :

    <Name>entrez votre nom</Name>
    
Note that we suppose the _input_ plugin would copy the extra `id` attribute to support referencing from the _label_

Radio buttons
---

    <p>Please indicate your method of payment:</p>
    <p>
      <xt:use types="t_payment_method" label="PaymentMethod"/>
    </p>
    <xt:component name="t_payment_method">
      <label><xt:use types="input" param="type=radio;name=payment_method;value=credit\ card;checked=true">Credit card</xt:use><br/>
      <label><xt:use types="input" param="type=radio;name=payment_method;value=debit\ card;checked=true">Debit card</xt:use><br/>
      <label><xt:use types="input" param="type=radio;name=payment_method;value=money\ card;checked=true">Money order</xt:use>
    </label>

Would generate : 

    <PaymentMethod>credit card</PaymentMethod>

If the form input element are placed inside an xt:repeat element, then we must be careful to isolate them :

* by wrapping each repeated row inside a `<form>` (difficult)
* by concatenating some unique generated key for each row to the HTML name attribute (this can be done in the init method called from the repeater)
  
> ### Extension
>
> `<xt:attribute types="t_payment_method" name="PaymentMethod"/>`
>
>  Would generate:
>
> `<{current tag name} PaymentMethod="credit card">`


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
