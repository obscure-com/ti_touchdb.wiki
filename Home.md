To learn more about TouchDB, the underlying implementation of this module, see the [TouchDB-iOS Wiki](https://github.com/couchbaselabs/TouchDB-iOS/wiki).  See the [Building](https://github.com/pegli/ti_touchdb/wiki/Building) page for information on how to build the module from source.

## Usage

Edit `tiapp.xml` and add the module to the `modules` section:

    <modules>
        <module version="0.3" platform="iphone">com.obscure.TiTouchDB</module>
    </modules>

Here's how to load up the module and get a database object:

    var TiTouchDB = require('com.obscure.TiTouchDB');
    var db = TiTouchDB.databaseNamed('books');
    db.ensureCreated();

See the [API documentation](/pegli/ti_touchdb/blob/master/mobile/ios/documentation/index.md) and [TouchBooks sample](/pegli/ti_touchdb/tree/master/samples/TouchBooks) for more information.