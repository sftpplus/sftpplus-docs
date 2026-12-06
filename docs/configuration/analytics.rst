Analytics and statistics
========================



Introduction
------------

The `analytics` resource records activity and monitors the state of SFTPPlus.
It always starts with SFTPPlus and starts automatically if stopped when another component needs it.
Its configuration is created automatically with UUID `DEFAULT-ANALYTICS`.

It records the last successful login for each account or administrator on each service.
This information is available as a Web Manager report.
Application account and administrator configuration pages also provide these records for the selected identity.
All these views require read permission for reports.
Each record includes the source IP address and its estimated country, autonomous system number (ASN), and network name,
resolved when the report is requested using the currently loaded :doc:`IP geolocation database <geoip-database>`.
GeoIP details are not stored in the analytics database,
so updated geolocation data also applies to historical login records.
Later logins replace the record for the same account and service;
logins through other services remain separate, including services using the same protocol.

In a cluster, the controller's report also includes successful logins from all nodes.
The database stores the originating node's pool UUID and instance name with each login.
Reports resolve pool names from the current configuration;
records from deleted pools retain their pool UUID.
Local logins have no pool UUID.
Existing records have no instance name until a subsequent login updates them.
Login records are updated asynchronously from authentication events,
normally within five seconds after the events reach the analytics resource.
The recorded timestamp is the time of authentication on the originating instance.
Delayed events do not replace newer login records.
Login events more than one hour ahead of the receiving server's clock are silently ignored by last-login reporting.
Keep cluster instance clocks synchronized to avoid losing these updates.
Malformed login events emit failure event `20191` and do not interrupt processing of subsequent events.
Login recording and successful authentication counters are collected while the analytics resource is running.

The resource stores file activity and metrics history in one embedded SQLite database for reports and dashboard graphs.
Removing an account from the configuration does not remove its last-login records from the analytics database.
The saved identity continues to appear in `sftpplus_user_info` Prometheus metrics after the account is removed.

At the configured monitoring interval, the resource emits events containing usage counters.
It also emits an event when resource usage reaches a configured limit.
You can connect these events to an `email-sender` event handler to receive alerts by email.

For example, this analytics resource checks usage every two minutes and emits an event when more than 1000 connections are active::

    [resources/DEFAULT-ANALYTICS]
    name = Analytics Engine
    type = analytics
    monitor_interval = 120
    connection_count_trigger = 1000

The resource also monitors configuration for upcoming expiration of certificates, PGP keys, accounts, and passwords.
See :doc:`alerts` for details and access rules.


Metrics history
---------------

Service, location, transfer, account, and process metrics are sampled every 30 seconds and when the resource stops.
Account samples are stored only when their counters change.
The Web Manager dashboard shows recorded metrics for the selected interval.
The configuration page for each service and location also shows its own connection and authentication activity alongside file activity and separate byte graphs for successful and failed operations in each direction.
Active connections are shown as daily peaks and as the highest peak in the selected range, rather than cumulative totals.
Transfer pages show successful and failed files and bytes sent for that transfer.
Account pages show successful logins, successful and failed files, and bytes sent and received across all services used by that account.
Administrator logins are exposed through Prometheus, but administrator metrics are not stored in the embedded metrics database or shown as graphs.
Failed logins are recorded for services, but not attributed to individual accounts or administrators.
A rejected attempt using an account's username could come from its owner or a brute force attempt by someone else; the identity has not been verified.
Administrators can review failed login attempts in the Web Manager Activity Log (audit log).

For administrator login analysis, filter the :doc:`Activity Log </administration/log-management>` by the `authentication-success` and `authentication-failure` event groups and the Web Manager service.
The success group includes accepted authentication steps that may still require more credentials; count event `20137` for successful credential checks.
Failure events record attempted usernames, which do not establish the identity of the person making the attempt.

Active connections are not attributed to individual accounts or administrators.
The percentage comparison uses the immediately preceding interval of the same length: the preceding number of days, months, or years selected in the graph.
It ends at the matching server-local time of day.
For example, at 14:30 today with 7 days selected, the comparison excludes samples after 14:30 on the final day of the previous period.
When the preceding period has no activity, a percentage increase is unavailable.
The 6-month graphs group values into seven-day intervals.
The 1-year and 2-year graphs group values by calendar month.
The number above each graph is the total for the selected range, or the highest peak for active connections.

..  figure:: /static/configuration/analytics-dashboard-light.png
    :alt: Successful and failed file counts, bytes sent and received, and daily activity graphs in the Web Manager.
    :figclass: light-only

    Recorded activity for the default 7-day interval in the Web Manager dashboard.

..  figure:: /static/configuration/analytics-dashboard-dark.png
    :alt: Successful and failed file counts, bytes sent and received, and daily activity graphs in the Web Manager.
    :figclass: dark-only

    Recorded activity for the default 7-day interval in the Web Manager dashboard.

Dashboard values summarize file activity, transferred bytes, and connection peaks in the selected range.
By default, these metrics samples and activity records are stored in `configuration/analytics.db3` in the SFTPPlus installation's `configuration` folder.
The database file is automatically kept between upgrades.
It uses the SQLite format and can be backed up or used by third-party tools for custom analytics.

Keeping it with the configuration means a backup of that folder includes both settings and their database.

..  note::

    Database changes are forward-only.
    To return to an older SFTPPlus version, restore a backup of the configuration folder made before the upgrade.

Data resolution and retention
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Metrics have 30-second resolution for the most recent 14 days, hourly resolution for the following 100 days, and daily resolution thereafter.
The daily retention period defaults to 2 years and is configurable from 1 to 10 years.

Two years of retained history allow the 1-year graph to compare against a complete preceding year once enough metrics have been recorded.
The 2-year graph needs at least 4 years of retained history for a complete comparison.
When the previous interval is only partly retained, the dashboard still calculates its percentage from the available data; the result can overstate growth.

Older activity is stored as hourly or daily summaries.
A comparison ending partway through an hour or day cannot split its summary at that exact time, so the percentage for older periods may be approximate.
For example, a comparison ending at 14:30 includes the whole 14:00 to 15:00 hourly summary if that summary falls on the comparison boundary.
Hourly summaries start on UTC hour boundaries.
In time zones with a half-hour or quarter-hour offset, activity near local midnight can appear on an adjacent day after it becomes daily history.
The rollup does not make special adjustments for daylight saving changes, so older graphs and comparisons can have small boundary differences.


analytics_database_path
-----------------------

:Optional: Yes
:Default value: `configuration/analytics.db3`
:Values: * Path to a file on the local filesystem.
:From version: 6.3.0
:Description:
    The SQLite database file used to store login and transfer activity,
    including records used to prevent duplicate transfers, and sampled metrics.
    Relative paths are resolved from the SFTPPlus installation directory.
    The parent directory must exist and be writable by the SFTPPlus service account.
    SFTPPlus creates the database file if it does not exist.

    To retain existing activity records when moving the database,
    stop SFTPPlus, move the file, update this option, and start SFTPPlus again.


enable_metrics_analytics
------------------------

:Default value: `yes`
:Optional: Yes
:Values: * `yes`
         * `no`
:From version: 6.3.0
:Description:
    Whether to record local metrics history for dashboard graphs.
    Set to `no` to stop local metrics sampling while retaining login and
    transfer activity records in the analytics database.
    This setting does not affect Prometheus metrics. They remain available
    whether local metrics analytics is enabled or disabled.


metrics_retention_years
-----------------------

:Default value: `2`
:Optional: Yes
:Values: * Integer from 1 to 10 years
:From version: 6.3.0
:Description:
    Number of years to keep aggregated daily metrics.
    Values below 1 are treated as 1 year; values above 10 are treated as 10 years.


monitor_interval
----------------

:Default value: 60
:Optional: No
:Values: * Number of seconds
:From version: 3.44.0
:Description:
    Time interval, in seconds, between system checks.

    This value is only used by analytics functionality that requires constant monitoring.
    For example, checking the resource usage or auto-disabling of inactive accounts.

    Login date, time, and transfer activity is recorded in real time.

    For production environments we recommend setting a value
    equal to or greater than 60 seconds.
    Lower values may impact the overall performance of the system.


memory_resident_trigger
-----------------------

:Default value: 0
:Optional: Yes
:Values: * Number of bytes
         * 0
:From version: 3.44.0
:Description:
    Amount of resident / non-swapped physical memory used by SFTPPlus,
    in bytes, for which to emit an exception event if its process is using
    more than the configured value.

    On Windows, it matches the `Mem Usage` column of the task manager.
    On other OSes, it matches the `RES` column of the `top` command.

    Leave it to 0 to disable triggering an event based on the usage of this
    resource.


memory_virtual_trigger
----------------------

:Default value: 0
:Optional: Yes
:Values: * Number of bytes
         * 0
:From version: 3.44.0
:Description:
    Total amount of virtual memory used by SFTPPlus, in bytes,
    for which to emit an exception event if its process is using
    more than the configured value.

    This includes both physical memory and swapped memory.

    On Windows, it matches the `VM Size` column of the task manager.
    On other OSes, it matches the `VIRT` column of the `top` command.

    Leave it to 0 to disable triggering an event based on the usage of this
    resource.


connection_count_trigger
------------------------

:Default value: 0
:Optional: Yes
:Values: * Number
         * 0
:From version: 3.44.0
:Description:
    Total number of connections (server-side and client-side) used by SFTPPlus
    for which to trigger an exceptional event.

    This includes the following connection categories:
    * Incoming connections made to file transfer services
    * Outgoing connections made to remote servers through configured transfers
    * Syslog / HTTP Authentication / HTTP Event Handlers connections
    * Connections made to the Web Manager service.

    Leave it to 0 to disable triggering an event based on the usage of this
    resource.


file_count_trigger
------------------

:Default value: 0
:Optional: Yes
:Values: * Number
         * 0
:From version: 3.44.0
:Description:
    Total number of local files used by SFTPPlus
    for which to trigger an exceptional event.

    This includes all files opened by SFTPPlus
    as part of file transfer operations or for administrative operations.

    For example, log files used by event handlers are included in this count.

    A single connection can trigger the opening of multiple local files.

    Leave it to 0 to disable triggering an event based on the usage of this
    resource.


thread_count_trigger
--------------------

:Default value: 0
:Optional: Yes
:Values: * Number
         * 0
:From version: 3.44.0
:Description:
    Total number of threads used by SFTPPlus
    for which to trigger an exceptional event.

    Take into consideration that multiple transfers can use the same thread.

    Leave it to 0 to disable triggering an event based on the usage of this
    resource.


certificate_expiration_warning
------------------------------

:Default value: 21
:Optional: Yes
:Values: * Number of days
         * 0
:From version: 5.15.0
:Description:
    A warning is generated in Web Manager and an event is emitted if
    SFTPPlus is configured with a certificate that is about to expire in less than the configured number of days.

    Set it to `0` to disable triggering these alerts.

    See :ref:`configuration-analytics-certificate-warnings` for details about the checks and the certificates they cover.


account_expiration_warning
--------------------------

:Default value: 21
:Optional: Yes
:Values: * Number of days
         * 0
:From version: 5.24.0
:Description:
    An event is emitted if an account is enabled and is configured to expire in less than the configured number of days.

    No event is emitted for accounts that don't have an expiration date configured
    or which are already expired.

    This is configured as number of days.

    This is checked once per day, at midnight, and when SFTPPlus starts.

    Set it to `0` to disable triggering these alerts.

    See :ref:`configuration-analytics-account-warnings` for details about the checks and administrator access.


password_expiration_warning
---------------------------

:Default value: 14
:Optional: Yes
:Values: * Number of days
         * 0
:From version: 5.24.0
:Description:
    An event is emitted if an account is enabled and is configured with a password that is about to expire in less than the configured number of days.

    No event is emitted when the password is already expired.

    This is configured as number of days.

    This is checked once per day, at midnight, and when SFTPPlus starts.

    Set it to `0` to disable triggering these alerts.

    See :ref:`configuration-analytics-account-warnings` for details about the checks and administrator access.


account_auto_disable_grace_interval
-----------------------------------

:Default value: `7`
:Optional: Yes
:Values: * Number of days
:From version: 5.15.0
:Description:
    Number of days to delay auto-disabling of an inactive account,
    based on date it was last changed.

    Inactive accounts are accounts that don't have successful logins,
    in the time interval configured for each account or each group using the `disable_on_inactivity` configuration option.

    For example, when an account is auto-disabled,
    you can manually re-enable the account and the `account_auto_disable_grace_interval` is the interval for which the account remains active.
    If no successful logins are performed in the grace interval,
    the account will be auto-disabled again.

    This configuration is also used for accounts that don't have any login records at all.
    For those accounts, the account configuration changed date is used as the base for the grace period.

    This should be configured with a value equal or greater than 1 day.

    It is recommended to configure it to a value smaller than the one configured for the `disable_on_inactivity` option set for accounts or groups.
