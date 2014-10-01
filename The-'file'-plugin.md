The 'file' plugin shares an 'upload' device. 

The 'upload' device implements an Ajax protocol to upload some data to a server. Currently the 'upload' device is also used by the 'photo' plugin.

The 'upload' device now uses the Ajax FormData API to create form data on the fly and submit it to the server.

At some point I hesitated with the XHR binary transfer API, maybe that would make sense to support both of them.

Here is an excerpt for the binary transfer API :

    //   this.xhr.open("POST", this.url || this.defaultUrl); // FIXME: store URL in base parameter of editor 
    //   this.xhr.overrideMimeType('text/plain; charset=x-user-defined-binary');  
    //   // Document id should have been set through a 'documentId' filter 
    //   // Document id is sent then "$$$" then photo data 
    //   // If I knew how to send a multipart message with XMLHTTPRequest that would be cleaner !
    //   var id = this.client.getDocumentId() || 'noid';
    //   this.xhr.sendAsBinary(id + "$$$" + this.client.getPayload().getAsBinary());
    //   // FIXME: encode parameters in URL ?
