List of features that will be deprecated soon

**Objectives** : make a lightweight repository easier to grasp, keep only essential features in the core library (axel.js) and leave extensions to external projects

Short term deprecated list :

* **templates** cleanup : only keep templates that demonstrate plugins / filters in the templates folder (eventually create a new repository axel-templates where to save mature templates such as Article)
* **service architecture** (`xte:service` and `service` filter) : remove that part of the library because it uses a very unusual declarative approach, prefer an alternative approach based on [[a JQuery-like wrapped set API|Wrapped-Set]] to interact with AXEL primitive editors in Javascript
* **noxml** filter (common.js) serves as a service output field, it does not need to be part of the document model since an alternative is to use the 'event' filter to display non serialized computed information
* **flow** remove XTiger flow extension since same effect (merging multiple data sources / data sinks) can be achieved server size too, eventually a XAL (XML Aggregation Language) dialect could be implemented in Javascript to be run client-side too
* **build.distrib** ant target since the Git repo is the distribution canal 
* **'layout'** plugin superseded by the 'style' filter




