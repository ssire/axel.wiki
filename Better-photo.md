Actions to improve the 'photo' upload plugin

## In progress ##

### Recovering from server-side failure

Currently if the user is replacing a photo and there is a failure, the plugin puts itself in an Error state and when saving the document the original photo is lost. We should not lost the photo when saving. 

A solution is to add a "dismissable error" state with a "dismiss" button in the plugin lens that would return to the original photo. In addition when saving the document, all the photos in "dismissable error" state would save the original photo.

EXTENSION: extend selection model to support browsing all the photos associated with the current document during an editing session. That would allow to easily swap photos (easier than current cut and paste).

## Not planned ##

### Support warning messages in server's response

This is explained in [[see Issue 13|https://github.com/ssire/axel/issues/13]] 

### Simplify communication protocol

Currently the plugin either uses a classical form submission with an embedded iframe 'xt-photo-target' frame to receive the server notification, or a 'dataform' submission simulating a form submission with XHR2 FormData. 

A deprecated binary form submission with XHR had been implemented, but its server-side counterpart is usually more complex. Its only justification was to be able to transmit dropped files, but this can be done with XHR2 FormData that should be available whenever the drag and drop API is available too.

With the **classical form submission** method the server is expected to return an HTML document only containing a Javascript call to `window.parent.finishTransmission` with either success or error code / message. This requires that the iframe parent window defines a `finishTransmission` method.

With the **XHR2 form submission** method the server is expected to return a plain text document with either success or error code / message.

Suggested simplifications: 

* use a single notification format to break the dependency between client / server code  (e.g. plain text, JSON)
* always use XHR2 FormData first if available
* fallback to the form submission with the embedded iframe otherwise

### User interface improvements

* using a preflighted request to manually set the URL name for the image
* resizing images (using direct manipulation handles) => maybe this can be implemented as a filter (?)
* do not use a lens, only manipulate the image (see 'file' upload plugin philosophy)
* give choice between upload a file or enter an image URL
* support drag and drop (including with image preview before saving)

***

## Done ##

### Server-side failure detection

**Objective** : detect that the server fails to return the standard notification and convert this to an error 

Since [commit](https://github.com/ssire/axel/commit/3427787af7754912398a9b1152947fef4bfa142a) the **classical form submission** method polls `frames['xt-photo-target'].document.body` until either the standard notification is received, or it detects a non standard content (e.g. an exception returned by the server), or too much time has ellapsed. 

Still need to check that with **XHR2 form submission** the code interpreting the answer reports non standard responses

EVENTUALLY when deploying AXEL with a given server there should be a way to register a function to decode non-standard notifications that depend of the server architecture (for instance eXist-DB exceptions).

