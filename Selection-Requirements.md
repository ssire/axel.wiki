## Activity infos

> **Objective** : understand use cases for selection requirements to decide how they can be covered with the existing plugins, filters and devices

 > **Status** : BRAINSTORMING

## Requirements

Basically the goal is to select an option in a list of options. The selected option value is usually a key dissociated from the label used to display the option. 

Some variations include : 

1. manage several appearances a-la XForms (compact, full) 
2. manage selection of single or multiple options 
3. download the list of options / labels from an external URL
4. provide keyboard shortcuts to filter out the list of options
5. support direct text entry to create new options ('datalist' HTML5 input)
6. provide autocomplete feature coupled with a cache to incrementally download the list of available options

Extra variations include : 

1. include images / icons URLs to represent choices with an image
2. replace option label with an arbitrary HTML snippet
3. using JSON for list of options representation

Some related issues include :

* syntactical (how to declare the variations)
* visual appearance (popup list, radio button, check boxes, input field)  
* communication protocols (3. and 6.)
* code sharing (in case we create different plugins, they obviously share some code) 

## Appearance and cardinality (1 and 2)

We could use two parameters like that :

    <xt:use types="select" param="appearance=native|compact|full;cardinality=single|multiple" ... >

* native : current AXEL implementation of 'select' plugin
* compact : a popup list (a-la HTML with select/option)
* full and single : radio buttons (horizontal layout)
* full and multiple : check boxes (horizontal layout)

Maybe a third parameter layout=horizontal|vertical|columns could be use to generate different layouts for the full appearance.

## Option initialization (3 and 6)

It is currently only possible to declare the list of available options inline, for instance :

    <xt:use types="select" label="Province" default="Anvers" values="1 2 3 4 ... 9 10"
      i18n="Anvers Brabant\ flamand Brabant\ wallon Fladre-Occidentale ... Luxembourg Namur"/>

Some other possibilities include :

1. use different syntax for declaration of options
2. use a _model=src_ parameter to retrieve the list of options from an external URL / web service
3. use a _autocomplete=src_ parameter to retrieve the list of options using an autocomplete protocol

### Option declaration syntax

We can pick up a generic format [taking inspiration from XForms](http://en.wikibooks.org/wiki/XForms/Select), such as (using the same example as above) :

    <xt:use types="select" label="Province">   
      <select default="1">
        <item >
          <label>Anvers</label>
          <value>1</value>
        </item>
        <item>
          <label>Brabant\ flamand</label>
          <value>2</value>
        </item>
        ...
        <item>
          <label>Namur</label>
          <value>10</value>
        </item>
      </select>
    </xt:use>

Or we may consider a more compact HTML select format:

    <xt:use types="select" label="Province">
      <select>
        <option value="1" checked="true">Anvers</option>
        <option value="2">Anvers</option>
        ...
        <option value="10">Namur</option>
      </select>
    </xt:use>

Note that in the case of the HTML select format, we may eventually consider directly initializing the innerHTML of the control to the data model representation. However this is quite limited since HTML option element only accepts plain text content (see the extra variations 1-2 above).

### Initialization from external web service (requirement 3)

Sample syntax (the name of the parameter, _model_, is taken from the notion of binding a control to a model in XForms_) :

    <xt:use types="select" param="model=/belgique/provinces"/>

where _/belgique/province_ would be the address of a web service returning the list of Belgian Provinces.

Download should start at template transformation. If it is asynchronous (best to improve user experience), then the plugin should manage an "initialization in progress" state to inform the user in case the options are not yet available.

### Initialization from external web service (caching model, requirement 6)

In that case, the plugin would manage an associated input field to allow the user to enter some characters. These characters would be sent to a webservice that would return the corresponding matches. 

Sample syntax :

    <xt:use types="select" param="autocomplete=/autocomplete/companies"/>

The presence of the _autocomplete_ param would imply _appearance=native;cardinality=single_, it would imply the presence of a text input field to enter the keyboard prefix. For that reason, maybe it is preferrable to use a different plugin name such as :

    <xt:use types="datalist" param="model=/autocomplete/companies"/>

Note that for performances reasons, the plugin would maintain a cache to avoid too much load on the server. This is common to the 'autocomplete' filter and for that reason it should reuse the 'autocomplete' device and its autocomplete protocol.

In that case we should also define if the user would be allow to enter a non recognized name or not, that would be useful for instance to create new data base record entries (see requirements 5). 

## Incremental keyboard filtering (4 and 6)

This is implicit then using am autocomplete field (requirement 6), however when using a pre-defined limited list of options, how to display the current keyboard prefix without the presence of a text input field ?

On suggestion is to limit filtering to one letter prefix (for instance to sort a list of countries by their first letter), or to ngrams using a timeout to reset the ngram input.

Sample syntax :

    <xt:use types="select" param="model=/models/countries" param="keyacceleration=true"/>

## Direct text entry (requirement 5)

In that case the field is equivalent to a 'text' entry with an 'autocomplete' filter :

    <xt:use types="text" param="filter=autocomplete;autocomplete_URL=/autocomplete/companies"/>

or if we want a form look and feel, we may use an 'input' plugin with a 'text' type :

    <xt:use types="input" param="type=text;filter=autocomplete;autocomplete_URL=/autocomplete/companies"/>

Do we need to create a specific purpose 'datalist' plugin ?

    <xt:use types="datalist" param="model=/autocomplete/companies"/>

## Output format (requirement 2 and 5)

In the most simple case (like current 'select'), the output is a text string representing the current value of the selected option. But what to output if :

* there are multiple selections
* the user is allowed to create new options

### Multiple selections (requirement 2)

One solution is to output a list with a pre-defined separator that can default to " " (space) as with XForms. So for instance : 'peperroni mushrooms garlic' (or '1 4 5')

Another solution is to duplicate the choices, duplicating the current label in context, so for instance :

    <xt:use types="select" label="Flavor" default="1" values="1 2 3 4 5 6"
      param="cardinality=zero-or-more"
      i18n="peperroni tomato herring mushrooms onion garlic"/>

Would generate:
  
    <Flavor>1</Flavor>
    <Flavor>4</Flavor>
    <Flavor>5</Flavor>

### User allowed to create new options

In that case we cannot only output the selected value, since users cab create new option labels. That supposes the output model is dual: the selected value and the selected label.

A flexible solution is to consider that in that case the selection plugin generates a string value containing to the selected option label, and an attribute with a default name set to 'Key' containing the selected option value or -1 if it is a new user edited option.

So for instance :

    <xt:use types="datalist" label="Company" param="model=/autocomplete/companies"/>    

Could output :

    <Company Key="7">ibm</Company>

Or with an unkown company label text entry : 

    <Company Key="-1">oppidoc</Company>

And :

    <xt:use types="datalist" label="societe" param="model=/autocomplete/companies;attribute=clef"/>    

Could output :

    <societe clef="7">ibm</societe>

We could also define a more exhaustive output grammar using a _label_ and a _value_ attribute to precisely define the XML output. For instance `param=label=Company;key=@Key` would be equivalent to the first example, while `param=label=Label;key=Key` would generate :





