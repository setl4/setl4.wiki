*## Loops, Iterators

*       Loops in SPITBOL have the form of a test followed by the loop body,
*       with the body ending with a branch back to the test.

*  For example, here is a loop that prints the first one hundred integers:

*```
*test
*           i = i + 1
*           le(i,100)                       :f(done)
*           output = i                      :(test)
*done
*```

*       This can also be written as:

*```
*test
*           output = le(i = i + 1,100) i    :s(test)
*```

*       Loops in SETL4 are constructed using the _loop_ and _next_ statements.

*       A loop has the form:

*```
*           loop(set,thisname)
*
*       set.next
*           var = next(set)     :f(set.done)
*           out(this)           :(set.next)
*       set.done
*```

*       The first operand specifies of _loop_ gives the set or range of values
*       of the iteration.  The optional second argument names a variable that is
*       updated as part of successful call to _next_.  The name _this_ is used
*       if the second argument is not given. The _loop_ statement above can be
*       written as _loop(set)_ or also _loop(set,.this)_ or _loop(set,'this').
*
*       Loops can have a specific variable associated with a loop.

*```
*           loop(set,.this.s)
*           ...
*       set.next
*           next(set)           :f(set.done)
*           out(this.s)         :(set.next)
*       set.done
*```

*       The _loop_ statement creates an instance of _iterator_ to control the
*       iteration. The _next_ statement advances the iteration by producing the
*       next element or failing if no more elements remain.

*       See the functions _prime_ and _primes_ defined below to see _loop_
*       and _next_ in action. See also the code for _exists_ and _forall_.

*       SETL4 provides the datatype _iterator_ to control iteration over a
*       range of integers, over a set, or over a map.

        data('iterator(iter.next,iter.start,iter.finis,iter.step,iter.thisname,'
.                     'iter.block,iter.blocks,iter.offset,iter.str)')

*       where

*-  _iter.next      last value returned by the iterator.

*-  The following fields are used to iterate over a range:

*-  _iter.start_    starting value for iteration

*-  _iter.finis_    finishing value for iteration

*-  _iter.step_     difference between values of an iteration

*-  _iter.thisname_ name of iteration variable to be update to iteration value

