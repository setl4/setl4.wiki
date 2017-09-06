*## Brief Introduction to SETL4

*       SETL4 extends SPITBOL by adding the datatype _set_ to represent finite sets.

*       A set is a collection of distinct elements: for example,  _{a,b,c}_ is a set,
*       as is _{a,b,c,a}_; however, _{a,b,c,a}_ has only three elements, and is
*       equal to _{a,b,c}_.

*       For example, the folowing SETL4 expression determines if the integer _P_ is prime:

*               !exists(|'int 2 P' @ 'multiple(P,this)')

*       where _multiple(a,b)_ is true if and only if _a_ is a multiple of _b_.

