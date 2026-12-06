.. _events-management:


Administration action events
============================


50000
^^^^^

:Message: Request does not contains an session id.
:Groups: administration, failure, failure-specific
:Log level: `warn`
:From version: 2.1.0
:Description: None



50001
^^^^^

:Message: Authentication failed. %(details)s
:Groups: administration, failure, authentication-failure
:Log level: `warn`
:From version: 2.1.0
:Description: None



50002
^^^^^

:Message: Process state read for "%(path)s" from manager API.
:Groups: administration, informational
:Log level: `trace`
:From version: 2.1.0
:Description: None
:Data:
  :path: The part of the process that was accessed.





50003
^^^^^

:Message: Internal error while applying the requested change from local manager. "%(details)s".
:Groups: administration, failure, failure-critical
:Log level: `critical`
:From version: 2.1.0
:Description: None
:Data:
  :details: Details about the error.





50004
^^^^^

:Message: Internal JSON-RPC error: %(details)s
:Groups: operational, administration, failure, failure-critical
:Log level: `critical`
:From version: 2.1.0
:Description: None



50005
^^^^^

:Message: All requested changes successfully applied. Changes: %(changes)s. Results: %(results)s.
:Groups: administration, operational, success
:Log level: `info`
:From version: 2.1.0
:Description: None
:Data:
  :changes: List of changes applied.


  :results: List of results after applying changes.





50006
^^^^^

:Message: Not all requested changes successfully applied. Changes: %(changes)s. Results: %(results)s.
:Groups: operational, administration, failure, failure-specific
:Log level: `warn`
:From version: 2.1.0
:Description: None
:Data:
  :changes: List of changes applied.


  :results: List of results after applying changes.





50007
^^^^^

:Message: %(kind)s administrator "%(name)s" logged in local manager as role "%(role)s".
:Groups: administration, success
:Log level: `info`
:From version: 2.1.0
:Description: None
:Data:
  :kind: The type of the authenticated administrator.


  :name: Name of administrator that was authenticated.


  :role: Name of the role associated with this administrator.





50008
^^^^^

:Message: Blocked IP "%(source_ip)s" removed from security policy "%(policy_name)s".
:Groups: administration, success
:Log level: `info`
:From version: 5.18.0
:Description: Generated when an administrator removes a blocked host from a security policy.
:Data:
  :policy_name: Name of the security policy from which the host was removed.


  :source_ip: The source IP address of the blocked host. Set to 'all' when all blocked hosts are removed.





50009
^^^^^

:Message: Administrative operation denied. %(details)s
:Groups: administration, failure
:Log level: `warn`
:From version: 4.15.0
:Description: None



50010
^^^^^

:Message: Administrator logged out from local manager. %(reason)s
:Groups: administration, success
:Log level: `info`
:From version: 2.1.0
:Description: None
:Data:
  :reason: Additional reason for ending the administrator session.





50011
^^^^^

:Message: Bad format for requested changes: %(changes)s. %(details)s
:Groups: administration, failure, failure-high
:Log level: `error`
:From version: 2.1.0
:Description: None
:Data:
  :changes: Changes are requested by local-manager.





50012
^^^^^

:Message: Failed to apply requested change: "%(details)s".
:Groups: administration, failure
:Log level: `warn`
:From version: 2.1.0
:Description: None
:Data:
  :details: Details about the error.





50013
^^^^^

:Message: Failed to process action for runnable with UUID %(uuid)s: %(details)s
:Groups: administration, failure
:Log level: `warn`
:From version: 2.1.0
:Description: None
:Data:
  :details: More details about the error.


  :uuid: UUID of the requested runnable.





50014
^^^^^

:Message: Web Manager request failed. %(details)s
:Groups: operational, administration, failure
:Log level: `warn`
:From version: 4.0.0
:Description: None



50015
^^^^^

:Message: Internal error. Failed processing the action for runnable with UUID: %(uuid)s. %(details)s
:Groups: administration, failure, failure-critical
:Log level: `critical`
:From version: 2.1.0
:Description: None
:Data:
  :uuid: UUID of the requested runnable.





50016
^^^^^

:Message: Failed to get content of database "%(database_uuid)s". %(details)s
:Groups: operational, administration, failure, failure-high
:Log level: `error`
:From version: 2.6.0
:Description: None.
:Data:
  :database_uuid: UUID of the database.


  :details: Error details.





50017
^^^^^

:Message: Configuration synchronization from node.
:Groups: administration, success
:Log level: `info`
:From version: 4.14.0
:Description: None



50018
^^^^^

:Message: Failed to apply the "%(operation)s" configuration change for "%(target)s": %(details)s
:Groups: operational, administration, failure, failure-high
:Log level: `error`
:From version: 4.27.0
:Description: None
:Data:
  :operation: The configuration operation that was performed,


  :target: The identification of the component for which the configuration was attempted.





50019
^^^^^

:Message: Failed to get configuration for database "%(database_uuid)s". Source: %(source)s. %(details)s
:Groups: operational, administration, failure, failure-high
:Log level: `error`
:From version: 2.6.0
:Description: None.
:Data:
  :database_uuid: UUID of the database.


  :details: Error details.


  :source: Data source name





50020
^^^^^

:Message: Failed to get %(source)s data since database "%(database_uuid)s" is not started.
:Groups: operational, administration, informational
:Log level: `trace`
:From version: 2.6.0
:Description: None.
:Data:
  :database_uuid: UUID of the database.


  :source: Data source name





50021
^^^^^

:Message: Vault item part "%(part_index)s:%(identifier)s" removed from "%(item_name)s".
:Groups: administration, success
:Log level: `info`
:From version: 5.20.0
:Description: None
:Data:
  :identifier: Identifier of the removed part.


  :item_name: The name of the item from which the part was removed.


  :part_index: Index of the removed part.





50022
^^^^^

:Message: Failed to get %(source)s database configuration for: "%(database_uuid)s".
:Groups: operational, administration, informational
:Log level: `trace`
:From version: 2.6.0
:Description: None.
:Data:
  :database_uuid: UUID of the database.


  :source: Data source name





50023
^^^^^

:Message: Failed to process the management action. %(details)s
:Groups: operational, administration, failure, failure-high
:Log level: `error`
:From version: 2.9.0
:Description: None



50024
^^^^^

:Message: Failed to generate SSH key or SSL key/csr. %(details)s
:Groups: operational, administration, failure, failure-high
:Log level: `error`
:From version: 2.12.0
:Description: None



50025
^^^^^

:Message: Internal error. Failed processing database entries. %(details)s
:Groups: operational, administration, failure
:Log level: `warn`
:From version: 3.0.0
:Description: None



50026
^^^^^

:Message: Successfully generated CSV logs from %(database_uuid)s.
:Groups: operational, administration, success
:Log level: `info`
:From version: 3.1.0
:Description: None
:Data:
  :database_uuid: UUID of the database.





50027
^^^^^

:Message: Error occurred while generating CSV logs from %(database_uuid)s. %(details)s
:Groups: operational, administration, failure
:Log level: `warn`
:From version: 3.1.0
:Description: None
:Data:
  :database_uuid: UUID of the database.





50028
^^^^^

:Message: Database operation took %(duration)ss to get %(size)s results from %(db_uuid)s.
:Groups: success, administration
:Log level: `info`
:From version: 4.31.0
:Description: None
:Data:
  :db_uuid: UUID of the database.


  :duration: Number of seconds it took to perform the operation.


  :size: Number of rows returned.





50029
^^^^^

:Message: Location "%(location)s" browsed at path "%(path)s".
:Groups: administration, success
:Log level: `info`
:From version: 5.18.0
:Description: None
:Data:
  :location: Name of the location that was browsed.


  :path: Path that was accessed.





50030
^^^^^

:Message: INI configuration exported for "%(path)s".
:Groups: administration, success
:Log level: `info`
:From version: 6.3.0
:Description: Emitted after a component or the full configuration is exported in INI format.
:Data:
  :path: The configuration path exported. A full export uses /configuration/.





50031
^^^^^

:Message: Failed request to close connections. %(count)s permitted. %(denied)s denied. %(failed)s failed to close.
:Groups: administration, failure
:Log level: `warn`
:From version: 6.3.0
:Description: Emitted after processing a connection-close request when a requested identifier was denied by service permissions or its closure raised an error. Count describes authorization; failed counts closure errors.
:Data:
  :count: Number of requested connection identifiers permitted by service permissions, deduplicated within each service, including connections that have already ended.


  :denied: Number of requested connection identifiers denied by service permissions.


  :failed: Number of permitted identifiers whose closure raised an error.


  :outcomes: Per-service, per-connection outcomes, included when a closure failed: closed, not_found, denied, or failed.





50032
^^^^^

:Message: Successful request to close %(count)s connections.
:Groups: administration, success
:Log level: `info`
:From version: 6.3.0
:Description: Emitted after processing a connection-close request when all requested identifiers were permitted and no closure raised an error, including empty selections and stale identifiers. Counts describe authorization, not how many active connections were closed.
:Data:
  :count: Number of requested connection identifiers permitted by service permissions, deduplicated within each service, including connections that have already ended.


