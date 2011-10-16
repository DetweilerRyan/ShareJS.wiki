OT for JSON Spec
================

OT for JSON allows multiple users to collaborate on arbitrary documents described by JSON. This document specifies what operations are valid and how those operations behave when multiple users are editing at the same time. If you want to know how to use JSON in ShareJS, see [[JSON Client API]].

The document is stored by a plain [JSON](http://json.org/) object. When the document is first created, the document is `null`.

To get started editing a JSON object from a browser, your code will look something like this:

```html
<script src="/socket.io/socket.io.js"></script>
<script src="/share/share.js"></script>
<script src="/share/json.js"></script>
<script>
  sharejs.open('mycooldoc', 'json', function(doc, error) {
    doc.submitOp([{p:[], od:null, oi:'hi'}]);
    ... etc
  });
</script>
```

Notice:

- There is an additional javascript script loaded (`json.js`). This file defines the JSON OT type for ShareJS. This additional include is not required from a node.js client.
- The type name of JSON documents is `json`.

There is a complicated multiplayer game written against the JSON OT stack in `examples/hex.html`. You can play it [here](http://sharejs.org:8000/hex.html).

Operations
----------

Like text operations, JSON operations are lists of components. The operation is a grouping of these components, applied in order.

Each operation component is an object with a `p:PATH` component. The path is a list of keys to reach the target element in the document. For example, given the following document:

    {'a':[100, 200, 300], 'b': 'hi'}

An operation to delete the first array element (`100`) would be the following:

    [{p:['a', 0], ld:100}]

The path (`['a', 0]`) describes how to reach the target element from the root. The first element is a key in the containing object and the second is an index into the array.

### Summary of operations

<table><tr><th>op</th><th>function</th></tr>
<tr><td><code>{p:[path], na:x}</code></td><td>adds <code>x</code> to the number at <code>[path]</code>.</td></tr>
<tr><td><code>{p:[path,offset], si:s}</code></td><td>inserts the string <code>s</code> at offset <code>offset</code> into the string at <code>[path]</code>.</td></tr>
<tr><td><code>{p:[path,offset], sd:s}</code></td><td>deletes the string <code>s</code> at offset <code>offset</code> from the string at <code>[path]</code>.</td></tr>
<tr><td><code>{p:[path,idx], li:obj}</code></td><td>inserts the object <code>obj</code> before the item at <code>idx</code> in the list at <code>[path]</code>.</td></tr>
<tr><td><code>{p:[path,idx], ld:obj}</code></td><td>deletes the object <code>obj</code> from the index <code>idx</code> in the list at <code>[path]</code>.</td></tr>
<tr><td><code>{p:[path,idx], ld:before, li:after}</code></td><td>replaces the object <code>before</code> at the index <code>idx</code> in the list at <code>[path]</code> with the object <code>after</code>.</td></tr>
<tr><td><code>{p:[path,idx1], lm:idx2}</code></td><td>moves the object at <code>idx1</code> before the object at index <code>idx2</code> in the list at <code>[path]</code>.</td></tr>
<tr><td><code>{p:[path,key], oi:obj}</code></td><td>inserts the object <code>obj</code> into the object at <code>[path]</code> with key <code>key</code>.</td></tr>
<tr><td><code>{p:[path,key], od:obj}</code></td><td>deletes the object <code>obj</code> with key <code>key</code> from the object at <code>[path]</code>.</td></tr>
<tr><td><code>{p:[path,key], od:before, oi:after}</code></td><td>replaces the object <code>before</code> with the object <code>after</code> at key <code>key</code> in the object at <code>[path]</code>.</td></tr>
</table>

---

### Number operations

The only operation you can perform on a number is to add to it. Remember, you can always replace the number with another number by operating on the number's container.

> Are there any other ways the format should support modifying numbers? Ideas:
>
> - Linear multiple as well (Ie, `x = Bx + C`)
> - MAX, MIN, etc? That would let you do timestamps...
>
> I can't think of any good use cases for those operations...

#### Add

Usage:

    {p:PATH, na:X}

Adds X to the number at PATH. If you want to subtract, add a negative number.

---

### String operations

The semantics of string operations is identical to the semantics of plain text operations. See [[Text Operations]] for specifics of how strings function under transformation.

For string operations, the path is augmented with an offset in the string. Eg, given the following object:

    {'key':[100,'abcde']}

If you wanted to delete the `'d'` from the string `'abcde'`, you would use the following operation:

    {p:['key',1,3],sd:'d'}

Note the path. The components, in order, are the key to the list, the index to the `'abcde'` string, and then the offset to the `'d'` character in the string.

#### Insert into a string

Usage:

    {p:PATH, si:TEXT}

Insert `TEXT` at the location specified by `PATH`. The path must specify an offset in a string.

#### Delete from a string

Usage:

    {p:PATH, sd:TEXT}

Delete `TEXT` at the location specified by `PATH`. The path must specify an offset in a string. `TEXT` must be contained at the location specified.

---

### Lists and Objects

Lists and objects have the same set of operations (_Insert_, _Delete_, _Replace_, _Move_) but their semantics are different. To avoid ambiguity inside the transform function, list operations and object operations are named differently. (`li`, `ld`, `lm` for lists and `oi`, `od` and `om` for objects).

#### Inserting, Deleting and Replacing in a list

Usage:

    Insert:  {p:PATH, li:NEWVALUE}
    Delete:  {p:PATH, ld:OLDVALUE}
    Replace: {p:PATH, ld:OLDVALUE, li:NEWVALUE}

Inserts, deletes, or replaces the element at `PATH`.

The last element in the path specifies an index in the list where elements will be deleted, inserted or replaced. The index must be valid (0 >= _new index_ >= _list length_). The indexes of existing list elements may change when new list elements are added or removed.

The replace operation:

    {p:PATH, ld:OLDVALUE, li:NEWVALUE}

is equivalent to a delete followed by an insert:

    {p:PATH, ld:OLDVALUE}
    {p:PATH, li:NEWVALUE}

Given the following list:

    [100, 300, 400]

applying the following operation:

    [{p:[1], li:{'yo':'hi there'}}, {p:[3], ld:400}]

would result in the following new list:

    [100, {'yo':'hi there'}, 300]


#### Inserting, Deleting and Replacing in an object

Usage:

    Insert:  {p:PATH, oi:NEWVALUE}
    Delete:  {p:PATH, od:OLDVALUE}
    Replace: {p:PATH, od:OLDVALUE, oi:NEWVALUE}

Set the element indicated by `PATH` from `OLDVALUE` to `NEWVALUE`. The last element of the path must be the key of the element to be inserted, deleted or replaced.

When inserting, the key must not already be used. When deleting or replacing a value, `OLDVALUE` must be equal to the current value the object has at the specified key.

As with lists, the replace operation:

    {p:PATH, od:OLDVALUE, oi:NEWVALUE}

is equivalent to a delete followed by an insert:

    {p:PATH, od:OLDVALUE}
    {p:PATH, oi:NEWVALUE}


#### Moving list elements

Usage:

    {p:PATH, lm:NEWINDEX}

Moves the list element specified by `PATH` to a different place in the list, with index `NEWINDEX`. Any elements between the old index and the new index will get new indicies, as appropriate.

The new index must be 0 <= _index_ < _list length_. The new index will be interpreted __after__ the element has been removed from its current position. Given the following data:

    ['a', 'b', 'c']

the following operation:

    [{p:[1], lm:2}]

will result in the following data:

    ['a', 'c', 'b']

> You can always move by deleting the element & inserting it back elsewhere, but if you do that, any operations on the deleted element will be lost.
