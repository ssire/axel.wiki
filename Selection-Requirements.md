## Activity infos

> **Objective** : understand general requirements for user's selection of options in list; find optimum plugins, filters and devices architecture for best coverage

 > **Status** : BRAINSTORMING

## Requirements

The user's task is to select an option in a list of options. The selected option value is usually a key dissociated from the label used to display the option. The list of options may be pre-defined (**closed list** selection) or opened to free user input (**opened list** selection). The opened list case blurs the difference between selecting an option in a list and suggesting some inputs on a text entry field which is required to enter free input.

Some variations include : 

1. manage several appearances a-la XForms
2. manage selection of single or multiple options 
3. download the list of options from an external URL
4. provide keyboard shortcuts to filter out a long list of options
5. suggest some live list of options from an external URL as user is typing (~ 3 + 4)
6. support free text entry to let user enter a new option
7. output different formats (option value only and / or option label)

Other related issues include :

* syntactical (how to declare the variations)
* visual appearance (popup list, radio button, check boxes, input field)  
* communication protocols
* code sharing (in case we create different plugins, they obviously share some code) 

This discussion concerns the following plugins :

* **closed list** selections => the [['select' plugin|Select-Plugin]]
* **opened list** selections => the 'text' plugin or the 'input' plugin augmented with a [['prefill' filter|Prefill]] or an [['autocomplete' filter|Autocomplete]].

The choice between the 'text' plugin or the 'input' plugin for opened list allows to choose between a document look or a form look.

A strong use case for coupling list selection with free user input is to allow the creation of new database entries or the selection of existing ones. This can be coupled with a [['prefill' binding|Prefill-Binding]] that fetches the corresponding database entry into the document to avoid multiple inputs in case of transclusion (with live or dead copies).

## Appearance and cardinality (1 and 2)

This applies only to **closed list** selection (implemented in the 'select' plugin).

Sample syntax :

    <xt:use types="select" param="appearance=native|compact|full;cardinality=single|multiple" ... >

* native : current AXEL implementation of 'select' plugin
* compact : a popup list (a-la HTML with select/option)
* full and single : radio buttons (horizontal layout)
* full and multiple : check boxes (horizontal layout)

A parameter `layout=horizontal|vertical|columns` can specify different layouts for the full appearance.

Some use case may require the extra variants : 

1. include images / icons URLs to represent choices with an image
2. replace option label with an arbitrary HTML snippet

## Initialization of the list of options (3 and 4)

This applies to **closed list** and to **opened list** selection. 

The first issue is to define an [[option list data format|Option-List-Format]]. 

The second issue is to declare the external URL. 

For the **closed list** implemented with the 'select' plugin, we suggest to use a model parameter (the name of the parameter, _model_, is taken from the notion of binding a control to a model in XForms_) :

    <xt:use types="select" param="model=/belgique/provinces"/>

where _/belgique/province_ would be the address of a web service returning the list of Belgian Provinces.

Download should start at template transformation. If it is asynchronous (best to improve user experience), then the plugin should manage an "initialization in progress" state to inform the user in case the options are not yet available.

For the **opened list**, as it uses a filter, the natural parameter name for the external URL comes from the filter name.

For a openend list with a prefilled list of options :

    <xt:use types="input" label="Profession" param="filter=prefill;prefill_URL=/prefill/job"/>

For an autocomplete list : 

    <xt:use types="text" param="filter=autocomplete;autocomplete_URL=/autocomplete/companies"/>

NOTE : using the syntax above it remains easy to change between a prefilled list of options and a closed list by changing the _types_ attribute to `select` and by changing the expression _filter=prefill;prefill_URL=_ by the expression `model=` in the _param_ attribute.

## Keyboard input feedback (requirement 4, 5 and 6)

This is implicit when using an **opened list** as the plugin shows a text entry when selecting/typing a new value.

When using a **closed list** with the 'select' plugin, we suggest to limit filtering to one letter prefix (for instance to sort a list of countries by their first letter), or to ngrams using a timeout to reset the ngram input, thus there would be no keyboard output.

Sample syntax :

    <xt:use types="select" param="model=/models/countries" param="keyacceleration=true"/>

## Output format variations (requirement 7)

In the most simple case (like current 'select'), the output is a text string representing the current value of the selected option. But how to handle :

* multiple selections
* free user input

### Multiple selections (requirement 2)

This only applies to closed list selection (the other types of multiple selections would be managed via an `xt:repeat`).

One solution is to output a list with a pre-defined separator that can default to " " (space) as with XForms. So for instance : 'peperroni mushrooms garlic' (or '1 4 5')

Another solution is to duplicate the choices, duplicating the current label in context, so for instance :

    <xt:use types="select" label="Flavor" default="1" values="1 2 3 4 5 6"
      param="cardinality=zero-or-more"
      i18n="peperroni tomato herring mushrooms onion garlic"/>

Would generate:
  
    <Flavor>1</Flavor>
    <Flavor>4</Flavor>
    <Flavor>5</Flavor>

TODO: define a parameter to select between variants ?

### Free user input

This applies to opened list selections (hence with 'prefill' or 'autocomplete' filters).

In that case we cannot only output the selected value. This is because when users create new options they will most likely edit the label associated with the key represented by the option's value. In that case the key will not exist and should be set to a conventional value usch as `-1`.

We propose two parameters to give template authors full control over the XML output vocabulary (examples given with _prefill_ filter) :

* the **prefill_xlabel** parameter to define how to ouput the label part of the selected option
* the **prefill_xvalue** parameter to define how to output the value part of the selected option

Both parameter's value would follow the same conventions :

* `-` would mean no output
* `#text` would mean to output current value as text (could be set only on one of both)
* `Name` would mean to output current value inside a `<Name>` element
* `@Name` would mean to output current value inside a `Name` attribute in the current label

So for instance : 

    <xt:use types="input" label="Company"
      param="filter=prefil;prefill_URL=/prefill/companies;prefill_xlabel=#text;prefill_xvalue=@Key"/>    

Would generate for a selection of "ibm" in the prefill list of options :

    <Company Key="7">ibm</Company>

And it would generate for a free user entry "oppidoc" :

    <Company Key="-1">oppidoc</Company>
