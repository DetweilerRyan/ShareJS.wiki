OT type Serialization:

 - client deserialization
  - refactored the lib/client/Doc.ingestData() method to conditionally deserialize the data into a snapshot if the type supports derserialization.
  - https://github.com/DetweilerRyan/ShareJS/blob/master/lib/client/doc.js#L224
  - ingestData is called on subscription and on fetch actions, make sure it still works on fetch
  - figure out how to unit test this stuff
 - client serialization:
    - NA, the client never sends the snapshot to the server; therefore, the client never needs to serialize the snapshot.

 - db serialization:
  - serialize here -> Livedb.prototype._writeSnapshotAfterSubmit
  - we don't have access to the registerd types from outside the OT module; therefore, we should implemented ot.serialize( snapshot ) and ot.deserialize( snapshot ) functions.
 - db deserialization:
  - deserialize here -> Livedb.prototype._getSnapshot