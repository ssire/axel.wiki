Currently list of options can only be initialized online :

    <xt:use types="select" label="Province" default="Anvers" values="1 2 3 4 ... 9 10"
      i18n="Anvers Brabant\ flamand Brabant\ wallon Fladre-Occidentale ... Luxembourg Namur"/>

The proposition is to define alternative syntaxes, in particular to be used :

* inline (as above)
* as result of a prefill request (to download the static list from an external URL)
* as resut of an autocomplete request (to download the list for a given prefix from an external URL)

It seems simpler to adopt a JSON format for the later two cases

## XML based syntax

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

## JSON Syntax

They depend on the [[prefill|Prefill]] or [[autocomplete|autocomplete]] protocols