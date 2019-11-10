`SampleDB` is a set of packages that allow you to work with the same set of data in various mediums.  

The 'DB' in SampleDB indicates that the data has a database-structure.  'Rows' are simply objects with properties. 

    { 

 'Tables' (or objectstores, or datasets, etc) are arrays of rows, usually with shared properties but some properties might not exist between all rows.    

## Installing and importing the package(s)

You'll likely be working with it to test code, so save it as a dev-dependency in your package.json file.  So download it from npm like this:

    npm install sampledb --save-dev

There are four .js files you can use.  All have the same data, just in different form:

    // client
    import sample from './node_modules/sampledb/dist/sampledb.client.js'; 
    import sampleIdb from './node_modules/sampledb/dist/sampledb.idb.js';

    // server
    let sample = require('sampledb'); // or require('./node_modules/sampledb/dist/sampledb.server.js');
    let sampleMongo = require('./node_modules/sampledb/dist/sampledb.mongo.js');

## Loading data, the quick way

The sampledb.client.js and sampledb.server.js can be used as is.  

For any other database, you have at least one other step.  But if all you desire is to load the same data as exists in sampledb.client.js, then it's pretty easy:

For IndexedDb, do:

    sampleIdb('SampleDB', true); 

For Mongo, spin up a server instance, then do:

    sampleMongo('mongodb://localhost:27017/SampleDB', true);

## Loading custom data

