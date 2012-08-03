Extend `repeat.js` repetition editor code to support new features.

**Requested features** :

* support undo delete (redo is not really necessary since it's just a question of clicking SHIT-(-) again)
* become resilient to external DOM slice reordering (drag-and-drop reordering, sorting using external library)
* support cross-repeaters cut-and-paste
* generate life cycle DOM event
* manage `id` attribute withen repeaters
* generate counters in repeaters
* support auto-repetition

## Undo support

All repeaters from a same "form" share a undo stack with cached slices of deleted rows.

**Where to paste a cached slice when undoing delete ?**

Solution : stores the index, paste at index if it still exists, paste at the end otherwise

**How to map the undo action ?**

Solutions : 
* use a key mapping intercepted in `keyboard.js`
* expose a global `xtiger.repeaters.undo` (or `$axel.undo`) method to allow menu / button bindings 

## Slice reordering resilience

If the repeater can be resilient to slice reordering, then it becomes possible to add drag and drop support in a totally decoupled way from AXEL code (e.g. using external libraries such as jQuery). Similarly it becomes possible to sort repeater rows.

Note that that seems feasible only to support drag-and-drop within a single repeater, to support cross-repeaters drag-and-drop is at least as difficult as to support cross-repeaters cut-and-paste (re-parenting repeater issue).

Currently that means making `getFirstNodeForSlice` resilient (and maybe `getSliceIndexForStartMarker` but it does not seem to be used). Note that `getFirstNodeForSlice` seems to be called : 

* while loading data immediatly after having added a sliceto get the last slice boundaries
* in service API only to get the first slice (at index 0) boundaries

## Cross-repeaters cut-and-paste

To allow moving some slices from one repeater to another

**Issues** :

* how to detect that two repeaters are _compatible_
* how to re-parent the slice once dropped in a new repeater

Two repeaters are compatible iff they share the same declaration. Basically, that means they share the same component, which we could record (repeater.componentId) while parsing/generating the editable DOM ?

Typical example: move Item between two repeaters generated from the same t_list component.

That notion also support reusing components with different contexts. For instance in the code below if would be possible to move an Item from context_1 to context_2 :

      <xt:component types="t_list"> 
        <xt:repeat minOccurs="1" maxOccurs="*" pseudoLabel="Item">
            <li><xt:use types="content" label="Item">élément de liste</xt:use><xt:menu-marker/></li>
        </xt:repeat>
      </xt:component>

      <xt:component types="t_context1">
         ...
         <xt:use types="t_list"/>
         ...
      </xt:component>

      <xt:component types="t_context2">
         ...
         <xt:use types="t_list"/>
         ...
      </xt:component>

Thus the code handling SHIFT-(+) would:

* paste the latest compatible slice from the CUT stack
* if there is a repeater change then re-parent the repeater

**Issue** : how does the UNDO stack interfer with the CUT stack ?

## Life cycle DOM event

Currently the repeater uses the can /execute mechanism to call `duplicate` and `remove` methods on all the plugins contained in a slice iff they are defined by a plugin. 

Couldn't we use also (or in place) custom DOM events.

**Benefits** : 

* not only plugins could get these events but any handler set by template container
* reusing browser event dispatching (more efficient)

The question remains of where to dispatch such events ? 

A typical scenario is to be able to register external handlers with nodes in a slice in a repetition, and to be able to register those handlers in repeated slices too, without touching plugins code. That would require to subscribe to a DUPLICATED event to an event source (which ones ?).

On solution could be to introduce a `xt:event-marker` marker similar to the `xt:menu-marker` to serve as the event source used by a repeater to generate events:
 
    <div id="someId">
       <xt:repeat>
         <xt:event-marker/>       
       </xt:repeat>
    </div>

then one could subscribe with:

    $('#someId').bind('DUPLICATED', callback)

## Manage `id` attribute withen repeaters

How to deal with `id` attributes in repeated slices 

## Generate counters in repeaters

How to generate numbers reflecting slice index in repeated content ?

Support the case where we want to serialize these numbers as part as the XML content (are there some use cases ?) ?

One solution is to use CSS to generate content maybe that is sufficient ? 

Example: 

* ordering forms (carts with several items)

## Support auto-repetition

**Objective** : define a mode that simulates classical text editors where hitting return on a paragraph generates a new paragraph

Basically there are two strategies to enable this feature :

* controlled by the repeater itself
* controlled by a filter placed on the field(s) that should trigger auto-repetition

For instance with the second solution, one could declare:

    <xt:repeat minOccurs="0" maxOccurs="*" pseudoLabel="p">
      <p><xt:use types="content" label="p" param="filter=autorepeat">Paragraph</xt:use></p>
    </xt:repeat>

then when validating the field the `autorepeat` filter would ask the parent repeater to create a new slice, then it would give focus to the same field in the new slice.

From a user experience pov we must define then how to cancel the new field if this is not the desired effect. Two potential solutions :

* use Ctrl-RC to trigger the new field creation, so that it will be only created when intended to
* track a second RC without intermediate input so that RC + RC would not create the new slice, this can be done with a timer to avoid the slice duplication once the user has understood it
