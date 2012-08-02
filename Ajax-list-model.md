## XML syntax to describe list of options in plugins

**Objective** : to download the list of options for plugins such as 'select' from a web service specified by URL. One of the expected benefit is to decouple the declaration of selection list options from the template source, thus simplifying creation of generated list options.

This feature would allow to replace something like :

    <xt:use types="select" option="unset" label="Province" default="Anvers"
            values="1 2 3 4 ... 9 10"
            i18n="Anvers Brabant\ flamand Brabant\ wallon Flandre-Occidentale ... Luxembourg Namur"/>

by 

    <xt:use types="select" option="unset" param="model=/belgique/provinces"/>

The _model_ parameter could become a convention to name the parameter indicating a URL from where to download additional data to initialize a plugin (_it's name is taken from the notion of binding a control to a model in XForms_). The downloading may start during template transformation (it should be asynchronous), or we can introduce AXEL life cycle events (or callbacks) into the plugin API for that purpose. 

From a UI point of view, the plugin should manage an "initialization in progress" state to inform the user in case the model is not immediately available.

Note: currently 'select' is the only plugin to select choices in a list, but we have some plans to create new ones, like a 'list' plugin that (like select in XForms) would allow to take several appearances (drop down list, radio buttons, etc.) and to support multiple selection.

### Data model representation format

We can pick up a generic format [taking inspiration from XForms](http://en.wikibooks.org/wiki/XForms/Select), such as (using the same example as above) :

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

Another option is to directly consider HTML select format:

    <select>
      <option value="1" selected="true">Anvers</option>
      <option value="2">Anvers</option>
      ...
      <option value="10">Namur</option>
    </select>

Note that in the case of the HTML select format, we may eventually consider directly initializing the innerHTML of the control to the data model representation. However this is quite limited since HTML option element only accepts plain text content (see _Other requirements_ below).

### Other requirements

The selection of a data model format may also depend of the following requirements that may or may not apply :

* JSON serialization (`/belgique/provinces.json`)
* include images / icons URLs to represent choices with an image
* replace Name with an arbitrary HTML snippet
