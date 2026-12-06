source_path
-----------

:Default value: Empty
:Optional: Yes
:Values: * Absolute path on the local file system.
         * Relative path to the server installation folder.
:From version: 2.10.0
:Description:
    Path to the monitored source folder.


recursive
---------

:Default value: `No`
:Optional: Yes
:From version: 2.10.0
:Values: * Yes
         * No
:Description:
    Determines whether the monitor should look for source files and folders
    only in the configured path, or recurse in all its descendant folders.


changes_poll_interval
---------------------

:Default value: `10`
:Optional: Yes
:From version: 3.0.0
:Values: * Number of seconds.
:Description:
    This is the time interval that defines the delay used to observe
    the changes in the monitored path and compare snapshots, a record of any
    changes, in a monitored folder.

    When set to zero or a negative number, the default value is used.


stable_interval
---------------

:Default value: `10`
:Optional: Yes
:From version: 2.10.0
:Values: * Number of seconds.
:Description:
    This is the interval after which a file is considered stable if no changes
    are made to it.

    These values should be greater than the value of `changes_poll_interval`.

    When the transfer is executed on a `cluster node` this value is increased by the `failover_interval` configured for that node's pool.
    On the `cluster controller`, there is no additional delay.


source_filter
-------------

:Default value: Empty
:Optional: Yes
:From version: 2.10.0
:Values: * Matching expressions, one per line.
         * Empty
:Description:
    Selects source files using :doc:`matching expressions </configuration/matching-expression>`.
    Leave empty to select all source files.
