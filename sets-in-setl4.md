*## Sets in SETL4

*       SETL4 provides several kinds of sets.

*       Sets of kind 'set' are a collection of distinct members.

*       Sets of kind 'map' consist of a series or ordered pairs,
*       called entries. The first element of an entry is the key,
*       and the second is the value.  No two entries in the map can
*       have the same key but different values.

*       Sets of kind 'iterator' consist of  integers of the form
*```
*       low, low + step, ... high
*```

*       or

*```
*       high, high - step ... low
*```

*       If only _low_ is specified, then the iteator is interpreted as 'iterator 1 low'.
*       For example, 'iterator 100' is the set 1, 2, ... 100.
*       and 'iterator 5 25 5' is the set {5 10 15 20 25}; where
*       iteration over the iterator will go in order 5, 10 ... 25.
*       'iterator 25 5 -5' is the same set; but iteration will
*       go in the order 25,20 ... 5.
*
*       If _high_ is less than _low_, then a negative step is undersood,
*       even if it is given as a positive value. For example, both
*       `iter 25 5 -5` and `iter 25 5 5' go in order "25, 20 ... 1"

*       Iterators support efficient iteration, but they provide only
*       the operations of iteration and membership; you cannot
*       add or remove an element from an iterator.

*       Sets of kind 'integer' are intended or sets of integers
*       containing many elements. See below for more details.

*       A sequence is a map defined on a set of consecutive positive integers.
*       For example 'sequence 5' is a map defined on 1, 2, ... 5.

*       Sequences are represented in the same way as a map. They differ from a map only
*       in that iteration over a sequence returns the values of the sequence, not the
*       instances of _entry_ that are returned when iterating over a map.

*       By convention, the kinds are writtten 'int', 'iter', 'map', 'seq', and 'set'.


