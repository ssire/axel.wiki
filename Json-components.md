**Objective** : to attract Javascript developers with a JSON syntax for XTiger XML

For instance :

    <html>
      <head>
        <xt:head label="Document">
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

Could be declared :

    <html>
      <head>
      <script>
        var templates = {
             'Document' : '<div class="Person"><Person/></div>', 
             'Person' : '<p><FirstName/><LastName/></p>',
              'FirstName' : '#text'
              'LastName' : {
                'content' : '#text',
                'key' : value
              }    
        };
      </script>
      </head>
      <body>
        <Document/>
      </body>
    </html>                    

**Issues** :

* how to declare attributes in JSON (`xt:attribute`)
* how to declare cardinality contraints in JSON (`xt:repeat minOccurs="1" maxOccurs="*"`)
* how to declare choice in JSON (`xt:use types="t1 t2 t3"`)
