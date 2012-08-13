List of features that will be deprecated soon

**Objectives** : make a lightweight repository easier to grasp, keep only essential features in the core library (axel.js) and leave extensions to external projects

Short term deprecated list :

* **templates** cleanup : only keep templates that demonstrate plugins / filters in the templates folder (eventually create a new repository axel-templates where to save mature templates such as Article)
* **service architecture** (`xte:service` and `service` filter) : remove that part of the library because it uses a very unusual declarative approach, prefer an alternative approach based on [[a JQuery-like wrapped set API|Wrapped-Set]] to interact with AXEL primitive editors in Javascript


