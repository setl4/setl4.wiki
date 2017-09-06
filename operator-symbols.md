*## SETL4  Operator Symbols

*       SETL4 provides the following operator symbols:
*
*       _#s_        returns the size of a string or set _s_
*       _x ~ s_     tests if _x_ is member of set _s_
*       _s @ e_     is equivalent to _filter(s,e)
*       _=s_        returns the value of the iteration variable (usually 'this') of a loop.

*       For example, _member(x,s)_ can be written _x ~ s_, _set.size(x)_ can be written
*       _#s_, and _filter(s,e)_ can be written _s @ e_.

*       Need to define _setl4.size_ before use of opsyn to allow use of '#'
*       as unary operator to return size of set or string.

