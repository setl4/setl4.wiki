*## Maps

*       A map defined on a finite set is a set of ordered pairs,
*       or entries, that define a relation between the first element of an entry,
*       its _key_, and the second element of the entry, the value of the map for _key_.

        data('entry(key,value)')

*       A set of ordered pairs is a map if and only if there do not exist two entries
*       _entry(a,b)_ and _entry(c,d)_ such that _a_ is equal to _c_ and _b_ is not equal to _d_.
*       For example, the map defined by the set _{[one,1],[2,two],[one,1]}_ is valid, but
*       one cannot define a map based on the set _{[one,1],[2,two],[one,3]}_.

*       However, SETL4 does allow the use of a set of pairs that would not
*       be allowed in stanard set theory to define a map. If two of more pairs
*       have the same first value, the the last such pair encountered defines the
*       value to be used. For exampe, the set _{entry(one,1),entry(2,two),entry(one,3)}_ produces
*       the same map as _{entry(one,3),entry(2,two)}_.

*       Though you can use _entry to give a key and its associated value, the
*       preferred convention is separate a key and its value with a colon.
*       allows you to write "key:value,"
*```
*           new('map' one:1 two:2 three:3')

*```

*       instead of

*```
*           new('map' entry('one',1) ' ' entry('two',2) ' ' entry('three',3) )
*```

*       Though in set theory, maps are defined in terms of sets, in the SETL4
*       implementation, sets are represented are maps, by mapping each element
*       to itself. For example, the set _{a,b,c}_ is kept as the map: {a:a,b:b,c:c}.

*       SETL4 supports adding entries to a set of kind _map_ by using the
*       key and value in the entry to define the value of the map for _key(entry)_
*       to be _value(entry)_.

*       The SPITBOL datatype TABLE provides the machinery to implement maps.
*       SPITBOL provides no way to determine the number of entries in a table
*       other than converting the map to an array. This is the only way in
*       SPITBOL to iterate over a SPITBOL table.

*       For this reason, maps are implemented using two tables: _index_ and _key_.
*       Each new entry added to a map is given an integer id, starting with one.
*       The field _index_ maps the id's to the associated pairs.
*       The entries in _index_ allow efficient iteration over the
*
*       The table _key_ maps keys in the map to the corresponding entry in the map.
*       The entries in _key_ permit efficient retrieval of the map's value for a given key.

*       SETL4 supports stacks by implementing them as a sequence. The fuction
*       _push()_ pushes a value on to the stack; the function _pop_ removes the
*       top value.


