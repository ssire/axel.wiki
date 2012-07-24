Extend `repeat.js` repetition editor code to support new features.

**Requested features** :

* support undo delete (redo is not really necessary since it's just a question of clicking SHIT-(-) again)
* become resilient to external DOM slice reordering (drag-and-drop reordering)
* support cross-repeaters cut-and-paste

## Undo support

All repeaters from a same "form" share a undo stack with cached slices of deleted rows.

**Where to paste a cached slice when undoing delete ?**

Solution : stores the index, paste at index if it still exists, paste at the end otherwise

**How to map the undo action ?**

Solutions : 
* use a key mapping intercepted in `keyboard.js`
* expose a global `xtiger.repeaters.undo` (or `$axel.undo`) method to allow menu / button bindings 

## Slice reordering resilience

If the repeater can be resilient to slice reordering, then it becomes possible to add drag and drop support in a totally decoupled way from AXEL code (e.g. using external libraries such as jQuery). 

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