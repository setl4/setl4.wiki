*## Additional Operations Provided as an Artifact of the Implementation

*       The use of the tables _set.index_ and _set.key_ to implement a set makes it
*       possible to provide some operations not available in in standard set theory.
*       For example, it is possible to retrieve elements using the function _get_.
*       _Get(s,i)_ retrieves the i-th element in the set.

*       The function _sorter_ can be used to determine the order in which the elements
*       of a set are accessed during an iteration, or to 'sort' the tables implementing
*       the set. For example, _sorter(s,'+v')_ sorts a map in increasing order of the
*       values of the map. _sorter(s,'-v')_ sorts the values in descendng order, and
*       so forth. For example, here is the code to find the ten members with
*       the largest values in a map:

*```
*           sorter(map,'-v')
*           largest = new('set')
*           iter = new('iter 1 10')
*           loop(set)
*
*       largest.add
*
*           add(largest,next(set))               :s(largest.add)
*```

*       _Sorter_ is used by the _show_ function to display the values of a set or
*       map in a standard order. For example, if _s_ is a set with the elements
*       'a', 'b' and 'c', then _show(s)_ yields `set 'a' 'b' 'c' }`, not
*       `set 'b' 'c' 'a' }`.

