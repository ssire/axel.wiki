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

## Complete example

This is pure brainstorming

Javascript file defining a template (e.g. `persons.js`) : 

    var aDate =  {
       'Day' : {
        '#content' : '#number',
        'bind' : '(. >= 0) and (. <= 31)'
       }
       'Month' : {
        '#content' : '#select',
        values : ['january', 'february', ...,  'december']
       },
       'Year' : {
        '#content' : '#number',
        'bind' : '(. > 1901) and (. < ' + new Date().Year() + ')'
       }
      };

    // basic components sharing mechanism
    $axel.components.define('dateType', ['<Day/>-<Month/>-<Year/>', aDate]);

    var templates = 
      {
       'Root' : '<div class="Person"><Persons/></div>', 
       'Persons' : '<repeat minOccurs="0" maxOccurs="1"><Person/></repeat>',
       'Person' : '<div class="sortable"><p><FirstName/><LastName/>(<span class="birthdate"><Birthdate option="unset"/></span> )<menu-marker/></p><Address/></div>',
       'Birthdate' :  $axel.components.reuse('dateType'), // similar to xt:import
       'FirstName' : '#text',
       'Address' : '<div class="address"><select><LongAddress/><ShortAddress/></select></div>',
       'LongAddress' : '<p><Line1/></p><p><Line2 option="unset"/></p><p><Code/><City/></p>',
       'ShortAddress' : '#text',
       'LastName' : {
         $content : '#text',
         class : 'sortkey'
        }
       };

    $axel.registerTemplate( 'persons', templates);
    /* 
      INTERNALS : terminal plugins registered via 
      #axel.registerPlugin('#text', TextFactory);
      #axel.registerPlugin('#number', NumberFactory);
      #axel.registerPlugin('#select', SelectFactory);
    */

XHTML file defining the editable page

    <!DOCTYPE html>

    <html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
    <head>
    	<meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>

    	<title>untitled</title>
    	<script type="text/javascript" charset="utf-8" src="axel.js"/>
    	<script type="text/javascript" charset="utf-8" src="persons.js"/>
    	<script type="text/javascript" charset="utf-8" src="sort.js"/> 
    	<!-- sort.js : hypothetical library to sort a set of elements identified with a class name 
    	               using a key target with a CSS selector
    	              e.g: $sort.sort('.sortable', '.sortkey') -->
    </head>

    <body>
      <p>Participants</p>
      <div data-editor="persons" data-src="persons.xml"/>
    </body>
    </html>
