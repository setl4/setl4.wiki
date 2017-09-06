*## Sets of integers

*       SETL4 sets of kind _integers' provide an efficient implementation of a set with
*       many non-negative integers, such as  a set with more than a million integers.
*
*       The set is represented by a table of strings, each with  _setl4.config.int_ characters,
*       so that the first block represents the integers `0 .. _setl4_config.int_ -1 and so forth.
*       Addition to  the set is done by setting the appropriate character in a block to '+'.
*       New blocks are allocated only when necesary.

*       The SPITBOL function BREAK is used to find the next element
*       in the set when iterating over the set.

