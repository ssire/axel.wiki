Improving text editing user experience with AXEL on iPad

report on some tests done with iOs 5.x...

## Good surprises

* 'content' plugin : iPad "next" and "prev" keyboard navigation work ! (but only to navigate between the 'content' fields)

## Unexpected behaviors on iPad

* while editing a 'text' or 'content' field, the 'blur' handler is not called when clicking in a non-editable area outside of the field => should we simulate it by tracking touch events outside of the field ? currently this is a minor problem as it is always possible to dismiss the keyboard from the keyboard

* the carret in a 'content' field is visible if and only if the field contains at least 1 character, this may be disturbing if the user deletes all the characters even if it works anyway

## Required adaptations

* 'select' plugin broken => replace 'mousedown' events with 'touchstart' events

## Known limitations

* 'text' plugin :

    * clicking on another 'text' field to change focus causes the keyboard to disappear, focus is sent to the target field but the user needs to touch again the field to make the keyboard appear => this seem to be a known issue with iOS (only a user event on the `<input>` or `<textarea>` causes the keyboard to appear, and in our case focus is  programmatically transfered because the click is on a handler) 

    * iPad "next" and "prev" keyboard navigation does not detect / chain the 'text' fields

    * TODO: check that `xtdom.focusAndMoveCaretTo` call to `setSelectionRange` works (but currently the offset is not correctly computed when editing in an iFrame)

* default content selection when first editing a 'text' or 'content' field

    * the call to  `aField.select()` in `xtdom.focusAndSelect` does not work with `<input>` and `<textarea>` => one solution is to clear the field value instead (same behavior as HTML5 placeholder attribute) using `aField.value = ''`

    * I dint' find a way to do it for a `contentEditable` span ('content' plugin) : `select()`, `setSelectionRange()`, `execCommand('selectAll')` all fail, and resetting the field value to the empty string makes the carret top disappear completely