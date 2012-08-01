## XML syntax to describe options for choices controls

**Objective** : to be able to load the list of options in plugins such as 'select' that present a list of choices to the user.

Note: currently 'select' is the only plugin to select choices in a list, but we have some plans to create new ones, like a 'list' plugin that (like select in XForms) would allow to take several appearances (drop down list, radio buttons, etc.) and to support multiple selections.

Replace something like : 

    <xt:use types="select" option="unset" label="Province" default="Anvers"
            values="1 2 3 4 ... 9 10"
            i18n="Anvers Brabant\ flamand Brabant\ wallon Flandre-Occidentale ... Luxembourg Namur"/>

by 

    <xt:use types="select" option="unset" param="select_model_URL=/belgique/provinces"/>

where the representation for the resource `/belgique/provinces` would be something like (values are unique) :

    <Choices Default="1">
      <Choice >
        <Name>Anvers</Name>
        <Value>1</Name>
      </Choice>
      <Choice>
        <Name>Brabant\ flamand</Name>
        <Value>2</Name>
      </Choice>
      ...
      <Choice>
        <Name>Namur</Name>
        <Value>10</Name>
      </Choice>
    </Choice>

Possible variants : 

* JSON serialization (`/belgique/provinces.json`)
* include images / icons URLs to represent choices with an image
* replace Name with an arbitrary HTML snippet

### Select instance URL declaration

Where to declare the URL of the list resource ?

* using the standard `param` attribute of XTiger XML  `param="select_model_URL=/belgique/provinces"` 
* creating a new attribute such as `model="/belgique/provinces"` (shorter), the `model` attribute could be generalized to any primitive editor supporting external configuration




