To learn more about TouchDB, the underlying implementation of this module, see the [TouchDB-iOS Wiki](https://github.com/couchbaselabs/TouchDB-iOS/wiki).

## Installation

TiTouchDB requires that the TouchDB and TouchDBListener frameworks are installed at build time.

1. Grab the module zip file from the Downloads section and place it in your Titanium folder (usually ~/Library/Application Support/Titanium).
1. Get the latest prebuilt TouchDB libraries from [the TouchDB Downloads](https://github.com/couchbaselabs/TouchDB-iOS/downloads) page.
1. Extract the TouchDB zip file and cd to the iOS folder.
1. Copy TouchDB.framework and TouchDBListener.framework to ~/Library/Frameworks, creating that folder if necessary.

## Usage

Here's how to load up the module and get a database object:

    var TiTouchDB = require('com.obscure.TiTouchDB');
    var db = TiTouchDB.databaseNamed('books');
    db.ensureCreated();

See the [API documentation](/pegli/ti_touchdb/blob/master/mobile/ios/documentation/index.md) and [TouchBooks sample](/pegli/ti_touchdb/tree/master/samples/TouchBooks) for more information.