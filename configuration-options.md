*## SETL4 Configuration Options

*       _setl4.config.channel.1_ is channel number for temporary files, that is,
*       files created on entry to a procedure and closed before returning from
*       the procedure.

        setl4.config.channel.1 = 3

*       Define initial sizes of tables when creating a set.

*       _setl4.config.set.table.size_ is default size for the _index_ and _key_ tables of a set.

        setl4.config.set.table.size = 1024
        setl4.config.set.table.size = 32000

*       _setl4.config.int.table.size_ is size of index and key tables in set of kind 'int.'

        setl4.config.int.table.size = 1000

*       _setl4.config.int_ is number of characters in the block for an integer set.
*       _setl4.config.int.init_ is string of spaces of size _setl4.config.int_.

        setl4.config.int = 1000
        setl4.config.int = 20
        setl4.config.int.init = dupl('-',setl4.config.int)

