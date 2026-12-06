Embedded database
=================



Introduction
------------

To configure an event handler which persists events using the embedded
SQLite database, use the type `database`.

Multiple embedded databases can be configured for storing different types of
events.

When using the database event handler, SFTPPlus will store / update
the newly generated events in an embedded SQLite3 database file.

The default configuration stores the logs for the last 7 days.
You can configure the number of days to meet your log retention policy.


Storage maintenance
-------------------

The Web Manager reports the database file size and the space occupied by unused pages
for each database event handler.
These values are cached and refreshed at startup, after each scheduled cleanup,
and after a manual vacuum operation.
The scheduled refresh runs every four hours, including when `auto_delete` is `0`.
The size is shown as unknown until the first measurement completes.
Later measurements and manual reclamation retain the previous values until a new measurement succeeds.
It does not track database growth between refreshes.

Removing old events makes their storage available for new events,
but does not normally reduce the database file size.
The reported reclaimable space estimates the storage that a vacuum can release.
Compacting partially filled pages can release additional space.

Use the Web Manager's `Reclaim space` action or the :doc:`administration API </developer/admin-api>`
to reclaim unused space while the database event handler is running.
The operation requires update permission for `operation/event-handlers/{UUID}`.
It preserves retained events and refreshes the cached storage values on completion.
Database startup and maintenance reject paths containing symbolic links.

..  note::
    Routine space reclamation is not recommended.
    SQLite reuses unused space for new events, avoiding repeated file growth
    and helping to limit filesystem fragmentation.
    If the volume of retained events stays the same, the database will need this space again.

    Consider reclaiming space after a lasting reduction in the volume of retained events,
    such as setting `auto_delete` to a shorter, nonzero retention period
    or narrowing the general filters to store fewer events.
    Reclaim space when you expect the database to remain smaller than its current size.

..  warning::
    Vacuum rewrites the database and can require free disk space of up to twice
    the current database file size, in addition to the existing file.
    Event writes wait while vacuum runs.
    Schedule space reclamation during a maintenance window when there is no traffic.


SQLite low-level details
------------------------

The default database is stored in a file named `log/server.db3`.
You can configure this name or configure SFTPPlus to store different log types in separate database files.

Inside the SQLite file,
the name of the table used to store the logs is `chevah_log_entries`.
In SQLite, to check all the fields from the table, you can use::

    | sqlite> SELECT * FROM sqlite_master WHERE type='table' and
      name='chevah_log_entries';

When maintaining the database with an external SQLite client,
use the `VACUUM` command to reclaim disk space::

    sqlite> VACUUM ;

You can use the SFTPPlus SQLite file with your own tools and scripts to implement custom reports or tasks.

.. include:: /configuration-events/events-commons.include.rst


path
----

:Default value: ''
:Optional: No
:Values: * Path on the local filesystem.
:From version: 4.0.0
:Description:
    Path of the SQLite database file in which events are stored.


auto_delete
-----------

:Default value: 0
:Optional: Yes
:Values: * Number of days
:From version: 3.42.0
:Description:
    Define the number of days after which older events are automatically
    removed from the database.

    Set it to `0` to keep all events, regardless of their age.

    ..  note::
        The removal of older entries is done when the handler starts
        and every 4 hours.
