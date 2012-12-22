JSON2 is a revamp of the JSON OT spec, which is hopefully cleaner and more useful than the original.

The current JSON OT implementation is ill-suited to some particular applications, making them difficult or impossible to build with ShareJS. The particular application which motivated this rethinking is editing a tree of todo-list items, a la [Workflowy](http://workflowy.com).

Key ideas:
- The invertibility requirement has been dropped. Invertibility was a large cost in implementation for little benefit to applications. JSON2 is non-invertible.
- Arrays and objects are distinguished not by separate op types, but by the last component of an op's path. If it's a number, the op is applied to an array, otherwise it's applied to an object. This means no more od/ld, just 'd'.
- Text operations are represented as 'suboperations', complete operations which are passed untouched to the text2 type. This opens the door to embedded documents (though we only support the text2 type for now).


With that in mind, here are the operations available in JSON2:

In the following, `k(path)` refers to the final element of the path (`k([1,2,'a']) == 'a'`) and `e(path)` refers to the list containing all but the final elements of `path` (`e([1,2,'a']) == [1,2]`).

<table><tr><th>op</th><th>function</th></tr>
<tr><td><code>{i:o, at:[path]}</code></td><td>inserts <code>o</code> at <code>[path]</code>. If <code>[path]</code> refers to a list, <code>o</code> will be inserted at position <code>k([path])</code> in the list. If <code>[path]</code> refers to an object, the key <code>k([path])</code> of the object at <code>e([path])</code> will be set to <code>o</code>.</td></tr>
<tr><td><code>{d:[path]}</code></td><td>removes the object at <code>[path]</code>.</td></tr>
<tr><td><code>{x:o, at:[path]}</code></td><td>replaces the object at <code>[path]</code> with <code>o</code>.</td></tr>
<tr><td><code>{m:[old], to:[new]}</code></td><td>moves the object at <code>[old]</code> to <code>[new]</code>. This is similar to deleting the object from <code>[old]</code> and inserting it at <code>[new]</code>.</td></tr>
<tr><td><code>{s:op, at:[path]}</code></td><td>applies the text2 op <code>op</code> to the string at <code>[path]</code>.</td></tr>
<tr><td><code>{+:n, at:[path]}</code></td><td>adds <code>n</code> to the number at <code>[path]</code>.</td></tr>
</table>