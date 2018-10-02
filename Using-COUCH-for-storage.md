The cheminfo visualizer is using CouchDB in the background.

# To access it from your view
## Modify the rest-on-couch-home
Add a new file in rest-on-couch-home/eln/views/mytest.js
```javascript
'use strict';

module.exports = {
    stocky: {
        map: function (doc) {
            if (doc.$type !== 'entry') return;
            var emitWithOwner = function (key, data) {
                for (var i = 0; i < doc.$owners.length; i++) {
                    if (key == null) {
                        emit([doc.$owners[i]], data);
                    } else {
                        emit([doc.$owners[i]].concat(key), data);
                    }
                }
            };
            var customMap = function(doc) {
                if (doc.$type !== 'entry' || doc.$kind !== 'mystuff') return;
                var getReference = function(entry) { return entry.$id; };
                var getToc = function(entry) { return {"reference":entry.test}; } ;
                var reference = getReference(doc);
                var toc = getToc(doc);
                toc.reference = reference;
                emitWithOwner(reference, toc);
            };
            customMap(doc);
        },
        reduce: '_count',
        withOwner: true
    }}
```

## Add this in a code executor
```javascript
var roc = API.cache('roc-stuff');
if(!roc) {
    roc = await new Roc({
            url: "http://<URL of your installation>/roc",
            database: "eln",
            processor: elnPlugin,
            kind: 'mystuff'
        }
    );
    API.cache('roc-stuff', roc);
}
roc.create({"$id": "testid", "id":"testid","test":"thing","$content":"somestuff"})
var options = {varName: 'samples'};
roc.query('stocky2', options);
```