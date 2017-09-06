*## Set Data Type

*       A set is a collection unequal objects, and is represented in SETL4 by the datatype _set_:

        data('set(set.kind,set.iter,set.index,set.key,set.size,set.encloser,'
.       'set.block,set.blocks,set.offset,set.str)')

*       where

*- _set.kind_          is the kind of the set: 'integer', 'iterator', 'map', 'sequence', or 'set'.
*                          The kind is specified when the set is created. The default kind is 'set'.
*                          The kinds are abbreviated below as:'int', 'iter', 'map', 'seq', or 'set'.

*- _set.iter_ iterator for controlling iteration over the set.

*- _set.index_         SPITBOL table used to map the integer id assigned
*                          each element to the value of the element.
*                           It is needed to support iteration.

*- _set.key_  SPITBOL table mapping set elements to index entries.

*- _set.size_          the current number of members.

*- _set.encloser_      characters used to enclose value when showing this set


*       The following fields are used only for sets of kind 'int':

*- _set.block_         block

*- _set.blocks_        number of blocks

*- _set.offset_        offset within block corresponding to a given integer

* _set.str_            is used to update the current block's membersip string
*                          for sets of kind 'init'


*       New elements in the set are assigned an integer id. The table _set.index_
*       maps the id to a key; it is used to iterate over the set. The table
*       _set.key_ maps a key to its associated value; it is used to retrieve element values.

