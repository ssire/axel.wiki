**Objective** : to attract Javascript developers with a JSON syntax for XTiger XML

For instance :

    <html>
      <head>
        <xt:head label="Root">
          <xt:component name="t_name">
            <p>
               <xt:use types="text" label="FirstName">First name</xt:use>
               <xt:use types="text" label="LastName" param="key=value">Last name</xt:use>
            </p>
          </xt:component>
        <xt:head>
      </head>     
      <body>
        <div class="Person"> 
          <xt:use types="t_name" label="Person"/>
        </div>
      </body>
    </html>

Could be written :

    <html>
      <head>
      <script>
        var templates = {
             'Root' : '<div class="Person"><Person/></div>', 
             'Person' : '<p><FirstName/><LastName/></p>',
             'FirstName' : '#text'
             'LastName' : {
               '#content' : '#text',
               'key' : value
             }    
        };
      </script>
      </head>
      <body>
        <Root/>
      </body>
    </html>                    

**Issues** :

* how to declare cardinality contraints in JSON (`xt:repeat minOccurs="1" maxOccurs="*"`)
* how to declare attributes in JSON (`xt:attribute`)
* how to declare choice in JSON (`xt:use types="t_1 t_2 t_3" label="A B C"`)
* how to deal with `id` attributes if they are declared in repeatable components
* how to declare repetition menu markers (`xt:menu-marker`)

## Cardinality constraints

    <xt:repeat minOccurs="1" maxOccurs="*">
      <xt:use types="t_name" label="Person"/>
    </xt:repeat>

Could be written :

    var templates = {
         'Person' : {
            '#content' : '<p><FirstName/><LastName/></p>',
            'minOccurs' : 1,
            'maxOccurs' : '*'
         }
