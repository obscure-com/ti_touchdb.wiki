To learn more about TouchDB, the underlying implementation of this module, see the [TouchDB-iOS Wiki](https://github.com/couchbaselabs/TouchDB-iOS/wiki).

## Installation

TiTouchDB requires that the TouchDB and TouchDBListener frameworks are installed at build time.

1. Grab the module zip file from the Downloads section and place it in your Titanium folder (usually ~/Library/Application Support/Titanium).
1. Get the latest prebuilt TouchDB libraries from [the TouchDB Downloads](https://github.com/couchbaselabs/TouchDB-iOS/downloads) page.
1. Extract the TouchDB zip file and cd to the iOS folder.
1. Copy TouchDB.framework and TouchDBListener.framework to ~/Library/Frameworks, creating that folder if necessary.

## Usage

At this time, the only way to interact with a TouchDB instance is through the HTTP interface.  I plan on adding an in-process, synchronous interface similar to [CouchCocoa](https://github.com/couchbaselabs/CouchCocoa) in the future.

Here's how to load up the module and start the embedded HTTP server:

    var TouchDB = require('com.obscure.ti_touchdb');
    var CouchClient = require('lib/couch_client').CouchClient;

    var client;
    TouchDB.startListenerOnPort(5985, function() {
      client = new CouchClient('http://localhost:5985/', null, true);
      // start up/populate your UI
    });

See samples/CouchBooks for a complete, working example.