Web Manager API
===============

The Web Manager provides a JSON-RPC 2.0 API for reading configuration, applying changes, and operating SFTPPlus components.
It uses the same administrator accounts and :doc:`role permissions </administration/admin-authorization>` as the Web Manager console.

Send HTTP POST requests to `/json` on the :doc:`Web Manager service </configuration/local-manager>`.
For example, use `https://sftpplus.example.com:10020/json`, replacing the host and port with those of your installation.
If the service has a `base_url_path`, add it before `/json`.


Requests and responses
----------------------

Send a JSON object with these members and the `Content-Type: application/json` header:

* `jsonrpc`: `"2.0"`.
* `id`: A request identifier, returned in the response.
* `method`: One of the method names documented below.
* `params`: An object containing named parameters, or an array of positional parameters.
  Use `{}` for methods without parameters.
* `session_id`: The session ID returned by `login`, when using session authentication without cookies.

The examples use named parameters.
Send one method call per request.

Responses contain `id`, `jsonrpc`, `result`, and `error`.
The server returns the numeric value `2.0` for `jsonrpc` and uses the content type `application/json-rpc`.
On success, `error` is `null` and `result` contains the method's return value.
On failure, `result` is `null` and `error` describes the failure.
Check `error` even when the HTTP status is 200.

Errors usually contain `code`, `message`, and `data`.
Some SFTPPlus operation errors use an event `id` instead of `code`, with details in `data`.
Common error codes are `50000` for a missing or expired session, `50001` for failed authentication, `-32601` for an unknown method, and `-32602` for invalid parameters.
The `apply` method also reports errors separately for each change, as described below.


Login and sessions
------------------

Call `login` with an administrator's username and password:

.. code-block:: shell

    curl 'https://sftpplus.example.com:10020/json' \
      --header 'Content-Type: application/json' \
      --data '{
        "jsonrpc": "2.0",
        "id": 1,
        "method": "login",
        "params": {"username": "admin", "password": "YOUR_PASSWORD"}
      }'

A successful response has this form:

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 1,
      "result": {"session_id": "YOUR_SESSION_ID"},
      "error": null
    }

Copy the returned session ID into the top-level `session_id` member of subsequent requests:

.. code-block:: shell

    curl 'https://sftpplus.example.com:10020/json' \
      --header 'Content-Type: application/json' \
      --data '{
        "jsonrpc": "2.0",
        "id": 2,
        "session_id": "YOUR_SESSION_ID",
        "method": "get_property",
        "params": {"path": "/configuration/server/"}
      }'

Clients that retain and resend the session cookie set during login can omit `session_id`.
Requests refresh the session's inactivity timeout.
Call `logout` when finished, or log in again if the session expires.
Only `login` and `is_valid_session` can be called without an authenticated session.


login
^^^^^

`login(username, password, instance="")`

Authenticates an administrator or cluster node and returns an object containing `session_id`.

Cluster nodes use the pool name as `username` and the pool sync password as `password`.
The optional `instance` parameter supplies the node name as text.
Only the first 40 characters are retained as the session's `instance_name`.
It defaults to empty for older clients and is ignored for administrator sessions.


logout
^^^^^^

`logout()`

Expires the current session and returns `true`.


is_valid_session
^^^^^^^^^^^^^^^^

`is_valid_session()`

Returns `{"is_valid": false}` when there is no authenticated session.
For a valid session, returns `is_valid: true`, `username`, the administrator's `uuid`, and `roles_uuid`.


ping
^^^^

`ping()`

Keeps the session active and returns `"pong"`.


Configuration and status
------------------------

The property tree contains `configuration`, `runnables` for component runtime properties, and `status` for server status.
Configuration sections contain components keyed by their UUIDs.
Configuration option names and structure match the :doc:`configuration reference </configuration/index>`.
For example, a service's `port` is directly under `/configuration/services/SERVICE_UUID/`.
Use JSON values such as numbers, booleans, strings, arrays, and objects for the corresponding properties.


get_index
^^^^^^^^^

`get_index()`

Returns the process property tree, including configuration and runtime properties, filtered by the administrator's read permissions.


get_property
^^^^^^^^^^^^

`get_property(path)`

Returns the readable properties below a branch of the tree.
Use an absolute path with a trailing slash, such as `/`, `/configuration/services/`, or `/runnables/`.
Read a component's branch to retrieve its individual option values.
Properties without read permission are omitted; some parent branches may remain as empty objects.


get_connections
^^^^^^^^^^^^^^^

`get_connections(components_uuid=[], users_uuid=[], peer_ips=[], limit=0)`

A response has this form:

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 1,
      "result": {
        "server_time": 1735689600.0,
        "has_more": false,
        "connections": [
          {
            "type": "session",
            "component_uuid": "SERVICE_UUID",
            "connection_type": "HTTPS Session",
            "opened_at": 1735689300.0,
            "connection_uuid": "CONNECTION_REFERENCE",
            "peer_ip": "192.0.2.10",
            "peer_port": 54321,
            "peer_country_code": "US",
            "peer_country_name": "United States",
            "peer_asn_number": "ASN15169",
            "peer_asn_name": "Google LLC",
            "user_name": "admin",
            "user_uuid": "USER_UUID",
            "authentication_uuid": "AUTHENTICATION_UUID",
            "authentication_name": "Application Accounts"
          }
        ]
      },
      "error": null
    }

`server_time` and `opened_at` are Unix timestamps in seconds.
`type` can be `connection`, `session`, `control`, or `data`.
`connection_uuid` is a non-secret, stable row identifier, not a session authentication credential.
The peer port is `0` when unknown; before authentication, the user name and UUID are `Unknown` and authentication fields are `null`.

The `component_uuid` identifies the service that accepted the connection.
Read that service's configuration to obtain its current name and type.
Connections can remain active after their service configuration is removed;
they retain the original service UUID and can still be closed through `close_connections`.
The `peer_country_*` and `peer_asn_*` fields contain available GeoIP information.
The server resolves `peer_country_name` from the two-letter country code.

Pass `components_uuid` as a list of service UUIDs to include.
Pass `users_uuid` as a list of account or administrator UUIDs to include across services.
Pass `peer_ips` as a list of remote IP addresses to include.
For example, `components_uuid=["SERVICE_A", "SERVICE_B"]` and `users_uuid=["USER_A", "USER_B"]`
return connections for either user on either service.
Omitting a list filter or passing an empty list leaves that filter unset.
Explicit `null` values are rejected.
Unknown UUIDs match no connections.

Each value in `peer_ips` matches an IP address exactly, independently of the remote port.
Connections from any listed address are included, subject to the other filters.
All supplied filters must match.
Clients resolve user names, service names, and protocols to UUID lists before requesting filtered results.
Other display sorting is performed by the client.
Results always place the oldest connections first.
`limit` is a nonnegative integer, with `0` returning all matching connections.
`has_more` is `true` when additional readable connections match the filters beyond the requested limit.

When `users_uuid` or `peer_ips` is a non-empty list,
the request checks only `read` permission on `/operation/services/`,
even if `components_uuid` is also supplied.
Empty user and IP lists leave their filters unset and do not enable global discovery.
Otherwise, only connections for services with `read` permission on `/operation/services/{UUID}` are returned.
Services without that permission are omitted, including when their UUIDs are explicitly requested.
Requests without any UUID or IP filter, including an empty `components_uuid` list,
also require `read` permission on `/operation/services/`.

An HTTP connection may be associated with its last authenticated session; the session is listed separately while it remains valid, even after its TCP connection closes.
The session's address is the last source address recorded for a request and respects the service's configured forwarded client header.
Sessions still expire according to the service's inactivity timeout.


close_connections
^^^^^^^^^^^^^^^^^

`close_connections(connections)`

Closes selected active connections or expires selected authenticated HTTP sessions.
Pass an object whose keys are service UUIDs and whose values are lists of connection identifiers returned by `get_connections`:

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 2,
      "session_id": "YOUR_SESSION_ID",
      "method": "close_connections",
      "params": {
        "connections": {
          "SERVICE_A": ["CONNECTION_REFERENCE_1", "CONNECTION_REFERENCE_2"],
          "SERVICE_B": ["CONNECTION_REFERENCE_3"]
        }
      }
    }

Checks `update` permission on `/operation/services/{UUID}` separately for each requested service.
A denied service is skipped while permitted services are processed.
Connections that have already ended are ignored.
Connections belonging to a removed service can still be closed using their original identifiers.
The result contains `connections`, `permitted`, and `denied`.
The `connections` mapping maps each requested service UUID to `true` when at least one connection closure was initiated,
`false` when access was permitted but no requested connection remained active or a closure failed,
or an empty list (`[]`) when permission was denied.
For example, `{"connections": {"SERVICE_A": true, "SERVICE_B": []}, "permitted": 2, "denied": 1}` indicates closure was initiated for `SERVICE_A` and denied for `SERVICE_B`.
The counts describe authorized and denied connection identifiers, including connections that have already ended.

A cleanup error affects only that selected connection; processing continues for the remaining identifiers.
When a closure raises an error, the response additionally contains `failed` (the error count)
and `outcomes`, mapping service UUIDs to connection UUIDs and their statuses:
`closed`, `not_found`, `denied`, or `failed`.
A failed cleanup can still abort its socket; `failed` does not imply that the socket remains open.
Event `50031` includes the failure count and, when nonzero, the same individual outcomes.

After processing each valid request, management event `50032` is emitted when all requested connections were permitted and no closure raised an error.
If at least one connection was denied or a closure failed, event `50031` is emitted in the failure group instead.
Both events identify the administrator and record `count` for the number authorized by service permissions.
Event `50031` also records `denied` for the number rejected by those permissions.
Duplicate identifiers within a service are counted once.
The counts include connections that have already ended;
`count` describes authorization, not the number of active connections closed.
Empty selections emit event `50032`, with `count` set to zero.
The normal protocol closure or logout event also records that the administrator closed the connection.
Active transfers on a closed connection can fail.
Expiring an HTTP session leaves all HTTP connections open.
Closing a Web Manager session signs out the administrator using that session.


configuration_ini
^^^^^^^^^^^^^^^^^

`configuration_ini("FAMILY/UUID")`

Returns the applied main configuration as an INI string.
Pass a component path, such as `services/SERVICE_UUID`, or `server` for the `[server]` section.
These exports omit the section header.
Omit `path`, or pass an empty string, to export the full configuration with section headers.

Exports omit `password` options and vault item sections.
Requests to export individual vault items are rejected.
The result is for reference only and cannot be used for backup or restore.

Requires `ini` permission.
See :doc:`Administrator authorization </administration/admin-authorization>` for permission configuration.


preview_source_filter
^^^^^^^^^^^^^^^^^^^^^

`preview_source_filter(expressions, samples)`

Tests draft source file filters against sample paths without saving configuration or accessing files.

Supply `expressions` as an array of matching expressions and `samples` as an array of file names or paths.
The preview uses the same matching rules as transfers.
Forward slashes and backslashes separate the file name from its parent path in samples.
Date expressions use the server's current date and time.

The result contains `results`, an array of objects with `value` and `matched`, and `error`, which is empty for a valid filter.
An invalid expression returns its explanation in `error` and an empty `results` array, even when no samples were supplied.
Permission failures use the usual JSON-RPC error response.


apply
^^^^^

`apply(changes)`

Applies configuration changes and saves the configuration.
Returns the readable process property tree with an additional `results` object keyed by the supplied change IDs.

The `changes` parameter of `apply` is an object keyed by client-selected change IDs.
Each change must contain `operation`, `path`, and `value`:

* `update`: Set the option at `path` to `value`.
* `create`: Create a component in the section at `path`, using an object of configuration options as `value`.
  The change result is the new component's UUID.
  New runnable components start automatically if enabled.
* `delete`: Remove the component at `path`.
  Include `value: null`.

Paths for `apply` are relative to `configuration`, without a leading slash.
Use hyphens in component family names, such as `event-handlers` and `vault-items`.
For example, this request changes a service's port:

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 3,
      "session_id": "YOUR_SESSION_ID",
      "method": "apply",
      "params": {
        "changes": {
          "change-1": {
            "operation": "update",
            "path": "services/SERVICE_UUID/port",
            "value": 10022
          }
        }
      }
    }

Replace `SERVICE_UUID` with a UUID returned by `get_index` or `get_property`.
For each entry in `result.results`, check `error`: `null` means success; otherwise it contains the change's error details.
The entry's `result` contains the operation's return value, such as a new component's UUID.
Changes are processed individually, so successful changes are kept when another change fails.
A failure to save the configuration is also reported in `results`.

For the port update above, a successful response contains the following result.
The process property tree is omitted from these two response examples; only `results` is shown within `result`.

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 3,
      "result": {
        "results": {
          "change-1": {
            "result": null,
            "error": null
          }
        }
      },
      "error": null
    }

If the administrator lacks update permission for the port, the response instead contains this per-change error.
The top-level `error` remains `null`, and the port is unchanged.
The timestamp is an example Unix timestamp.

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 3,
      "result": {
        "results": {
          "change-1": {
            "result": null,
            "error": {
              "id": "50009",
              "timestamp": 1789430400.0,
              "data": {
                "details": "Action \"update\" denied for \"/configuration/services/SERVICE_UUID/port/\"."
              }
            }
          }
        }
      },
      "error": null
    }


Component operations
--------------------

For these methods, `family` identifies the component collection, such as `services`, `locations`, `resources`, `transfers`, or `event-handlers`.
Use the collection name and component `uuid` from `runnables` in the property tree, replacing underscores in the family name with hyphens.
Operating a component requires update permission for its operation path.
The `active_on_node` field returned by start, activate, stop, and restart indicates whether the component is assigned to the current node.
For transfers, this field is independent of the global startup activation setting.


runnable_start
^^^^^^^^^^^^^^

`runnable_start(family, uuid)`

Starts the component and returns its node activation status and runtime properties.
This manual operation starts the component regardless of its cluster assignment.

For example, start an existing, stopped SFTP service using its UUID in place of `SERVICE_UUID`.
The service must already have a valid configuration, including its SSH host key and listening address.

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 4,
      "session_id": "YOUR_SESSION_ID",
      "method": "runnable_start",
      "params": {
        "family": "services",
        "uuid": "SERVICE_UUID"
      }
    }

A successful response includes the following runtime properties; other properties are omitted here.

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 4,
      "result": {
        "uuid": "SERVICE_UUID",
        "state": "Started",
        "active_on_node": true
      },
      "error": null
    }


runnable_activate
^^^^^^^^^^^^^^^^^

`runnable_activate(family, uuid)`

Starts the component only when it is assigned to the current node.
It ignores the global transfer startup setting.
When the component is not assigned to the node, the operation succeeds without starting it and returns `active_on_node = false`.
The response has the same runtime properties as `runnable_start`.


runnable_stop
^^^^^^^^^^^^^

`runnable_stop(family, uuid)`

Stops the component and returns its runtime properties and node activation status.


runnable_restart
^^^^^^^^^^^^^^^^

`runnable_restart(family, uuid)`

Restarts the component and returns its runtime properties and node activation status.


runnable_check
^^^^^^^^^^^^^^

`runnable_check(family, configuration, tls_trusted_certificates=None)`

Tests the supplied configuration object and returns the component's check result, or an error if the check fails.
Include `uuid` when checking changes to an existing component; omit it for a new component.
A check can temporarily start a component or connect to an external service.

For TLS clients, an optional `tls_trusted_certificates` object can supply temporary trust material.
Its `type` must be `pinned-keys` for a server certificate or public key,
or `trusted-certificates` for a certification authority.
Its `content_update` contains the PEM text.
The certificate is used only for this check and is removed afterward, even if the check fails.
Certificates automatically discovered or pinned during a check are also removed.


as2_partner_check
^^^^^^^^^^^^^^^^^

`as2_partner_check(uuid)`

Validates the saved default sending configuration of an `as2-partner` profile.
Returns an object with an `error` string;
an empty string means that no configuration error was found.
Requires read permission only for the partner profile.

The check validates configuration references and local AS2 sending requirements.
It does not start a transfer, contact the partner, or deliver a file.
Save pending edits before requesting the check.
Verify delivery and MDN processing separately by sending a test file through the transfer.


location_browse
^^^^^^^^^^^^^^^

`location_browse(uuid, path)`

Lists a directory at `path` on the location identified by `uuid`.
Returns the location's directory listing, including its `members`.
Requires read permission for the location's browse operation.

For example, list `/incoming` on a running location, replacing `LOCATION_UUID` with its UUID.

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 5,
      "session_id": "YOUR_SESSION_ID",
      "method": "location_browse",
      "params": {
        "uuid": "LOCATION_UUID",
        "path": "/incoming"
      }
    }

For an empty directory on a location rooted at `/`, a successful response is:

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 5,
      "result": {
        "path": "/incoming",
        "root": "/",
        "parent": "/",
        "members": []
      },
      "error": null
    }


Database queries
----------------


db_fetch
^^^^^^^^

`db_fetch(page=0, limit=100, criteria=null, sorting=null, db_uuid=null)`

Input arguments:

* `page`: zero-based page number, defaulting to 0.
* `limit`: maximum number of rows returned, defaulting to 100.
* `criteria`: row filters, for example `[[["message", "contains", "login"]]]`.
  Each condition contains a column name, an operator, and a value.
  Conditions within a group are combined with OR; groups are combined with AND.
  Supported operators are `=`, `!=`, `<`, `>`, `<=`, `>=`, and, for text columns, `contains` and `!contains`.
  Column names depend on the selected database.
  Omit this argument to return unfiltered rows.
* `sorting`: a column and an `ASC` or `DESC` order, for example `{"id": "DESC"}`.
  Omit this argument to use the database's default ordering.
* `db_uuid`: a database event handler's UUID.
  Omit this argument to query the default analytics database.

Returns an object with:

* `data`: the matching database rows.
* `duration`: server-side elapsed time in seconds, including result processing
  but excluding response serialization and network transfer.
* `last_id`: the highest stored row ID before the fetch, independent of filters
  and pagination, or zero when the table is empty.
  Returned rows never exceed this ID.

Analytics starts automatically; database event handlers must already be running.
Access requires read permission for the selected log or for reports when using the analytics database.

Analytics rows contain the last successful login for each account or administrator on each service.
Use `[[["account_uuid", "=", "ACCOUNT_UUID"]]]` to select a single account,
and `{"last_login_successful_timestamp": "DESC"}` to return its most recent logins first.
The `protocol` and `service_uuid` fields identify the service type and service instance.
The `last_login_successful_peer` field contains the source IP address.
The `last_login_successful_country_code`, `last_login_successful_country_name`,
`last_login_successful_asn_number`, and `last_login_successful_asn_name` fields contain GeoIP information resolved from the currently loaded database when the report is requested.
These fields are added to query results and are not stored database columns;
they cannot be used in `criteria` or `sorting`.
ASN numbers use the `ASN` prefix, for example `ASN15169`.
Unknown values are empty strings.


db_vacuum
^^^^^^^^^

`db_vacuum(db_uuid)`

Reclaims unused space in a running database event handler.
The required `db_uuid` identifies that handler; the default analytics database is not supported.
Access requires update permission for `operation/event-handlers/{UUID}`.
Unknown UUIDs, other event handler types, stopped handlers,
and database paths containing symbolic links are rejected.

Returns `{"database_size": 65536, "database_free_size": 0}` after vacuum and the storage refresh complete.
Both values are in bytes.
`database_size` is the database file size,
and `database_free_size` is the space occupied by unused database pages.
A zero `database_free_size` means there are no unused pages.
If the handler is stopped while vacuum or the subsequent size refresh is in progress,
both values are returned as zero because the storage measurements are unavailable.

See :doc:`database storage maintenance </configuration-events/database>`
for refresh intervals, disk space requirements, and effects on event writes.


Blocked IP addresses
--------------------

For these methods, `uuid` identifies a security policy.
Listing requires read permission for the policy's operation path; removing entries requires update permission.


get_blocked_ips
^^^^^^^^^^^^^^^

`get_blocked_ips(uuid, pattern)`

Returns entries containing `source_ip`, `failure_count`, `last_failure`, and `banned_since`,
plus `country_code`, `country_name`, `asn_number`, and `asn_name`.
Unknown GeoIP values are empty strings.
ASN numbers use the `ASN` prefix.
A pattern of at least three characters matches addresses containing that text.
A shorter pattern, including an empty string, returns up to ten of the most recently blocked addresses.

For example, find addresses containing `192.0.2`, replacing `POLICY_UUID` with the security policy UUID.

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 6,
      "session_id": "YOUR_SESSION_ID",
      "method": "get_blocked_ips",
      "params": {
        "uuid": "POLICY_UUID",
        "pattern": "192.0.2"
      }
    }

A successful response with one matching address is shown below.
`last_failure` and `banned_since` are Unix timestamps.
The count and timestamps depend on recorded authentication failures.
`banned_since` records when the IP reached the ban threshold and remains unchanged by further failed attempts during the ban.
If the original ban time is unknown, the current time is recorded when the ban is first listed.

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 6,
      "result": [
        {
          "source_ip": "192.0.2.10",
          "failure_count": 5,
          "last_failure": 1789430400.0,
          "banned_since": 1789430400.0,
          "country_code": "",
          "country_name": "",
          "asn_number": "",
          "asn_name": ""
        }
      ],
      "error": null
    }


delete_blocked_ip
^^^^^^^^^^^^^^^^^

`delete_blocked_ip(uuid, host)`

Removes the failure record for the IP address in `host`.
Returns `true` if a record was removed, otherwise `false`.


clear_blocked_ips
^^^^^^^^^^^^^^^^^

`clear_blocked_ips(uuid)`

Clears the policy's recorded IP failures.
Returns `true` if any records were removed, otherwise `false`.


Keys, certificates, and vault items
-----------------------------------

Optional parameters below show their defaults.
Key sizes are in bits.

For methods accepting `upload_uuid`, pass `null` (Python `None`) and supply the text in `import_content`.
The `upload_uuid` parameter is required and is reserved for internal use by the Web Manager when uploading binary files.
Use `import_password` to decrypt protected input.

These generation and import methods return content for use in a subsequent configuration change.
Use `apply` to save it in a vault item.


ssh_key_generate
^^^^^^^^^^^^^^^^

`ssh_key_generate(type="rsa", size=3072)`

Generates an SSH key and returns `content` and `attributes`, including the public key and fingerprints.

For example, generate a 3072-bit RSA key:

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 7,
      "session_id": "YOUR_SESSION_ID",
      "method": "ssh_key_generate",
      "params": {
        "type": "rsa",
        "size": 3072
      }
    }

A successful response has the following form, with only selected attributes shown.
The key strings are abbreviated with `...`; the actual response contains the complete generated private and public keys.

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 7,
      "result": {
        "content": "-----BEGIN OPENSSH PRIVATE KEY-----\n...\n-----END OPENSSH PRIVATE KEY-----",
        "attributes": {
          "is_public": false,
          "is_encrypted": false,
          "key_type": "RSA",
          "key_size": 3072,
          "public_content": "ssh-rsa ..."
        }
      },
      "error": null
    }


ssh_key_export
^^^^^^^^^^^^^^

`ssh_key_export(upload_uuid, import_content="", import_password="")`

Reads an SSH key and returns its OpenSSH `content`, `attributes`, and detected `import_format`.

Set `upload_uuid` to `null` (Python `None`); binary file upload IDs are reserved for internal Web Manager use.


pgp_key_generate
^^^^^^^^^^^^^^^^

`pgp_key_generate(name, email, comment, type="rsa", size=3072, expire=0)`

Generates an OpenPGP key and returns `attributes` plus armored `public_content` and `private_content`.
Supply at least one nonempty `name` or `email`; `comment` can be empty.
`expire` is the number of months until expiration, or `0` for no expiration.

For example, generate an RSA key for file encryption with no expiration:

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 8,
      "session_id": "YOUR_SESSION_ID",
      "method": "pgp_key_generate",
      "params": {
        "name": "File Transfer",
        "email": "files@example.com",
        "comment": "File encryption",
        "type": "rsa",
        "size": 3072,
        "expire": 0
      }
    }

A successful response has the following form, with only selected attributes shown.
The armored key strings are abbreviated with `...`; retain the complete `private_content` value to use in the import example below.

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 8,
      "result": {
        "attributes": {
          "is_public": false,
          "is_encrypted": false,
          "key_type": "RSA",
          "key_size": 3072,
          "name": "File Transfer",
          "email": "files@example.com",
          "comment": "File encryption",
          "expires_at": ""
        },
        "public_content": "-----BEGIN PGP PUBLIC KEY BLOCK-----\n...\n-----END PGP PUBLIC KEY BLOCK-----",
        "private_content": "-----BEGIN PGP PRIVATE KEY BLOCK-----\n...\n-----END PGP PRIVATE KEY BLOCK-----"
      },
      "error": null
    }


pgp_key_export
^^^^^^^^^^^^^^

`pgp_key_export(upload_uuid, import_content="", import_password=null)`

Reads an OpenPGP key and returns `attributes` plus armored `public_content` and `private_content`.

Set `upload_uuid` to `null` (Python `None`); binary file upload IDs are reserved for internal Web Manager use.
For example, import the private key generated above.
Replace `YOUR_PRIVATE_KEY_CONTENT` with the complete `private_content` string from that response, encoding its line breaks as `\\n` in JSON.

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 9,
      "session_id": "YOUR_SESSION_ID",
      "method": "pgp_key_export",
      "params": {
        "upload_uuid": null,
        "import_content": "YOUR_PRIVATE_KEY_CONTENT",
        "import_password": null
      }
    }

A successful response has the following form, with only selected attributes shown and armored key strings abbreviated with `...`.

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 9,
      "result": {
        "attributes": {
          "is_public": false,
          "is_encrypted": false,
          "key_type": "RSA",
          "key_size": 3072
        },
        "public_content": "-----BEGIN PGP PUBLIC KEY BLOCK-----\n...\n-----END PGP PUBLIC KEY BLOCK-----",
        "private_content": "-----BEGIN PGP PRIVATE KEY BLOCK-----\n...\n-----END PGP PRIVATE KEY BLOCK-----"
      },
      "error": null
    }


trusted_certificates_export
^^^^^^^^^^^^^^^^^^^^^^^^^^^

`trusted_certificates_export(upload_uuid, import_content="", import_password="", item_uuid="")`

Reads trusted certificates and returns their `attributes` and PEM `public_content`.
If `item_uuid` is supplied, appends that vault item's existing content to the returned content.
Requires read permission for the referenced vault item when `item_uuid` is supplied.


pinned_keys_export
^^^^^^^^^^^^^^^^^^

`pinned_keys_export(upload_uuid, import_content="", item_uuid="")`

Reads pinned keys and returns their `attributes` and `public_content`.
If `item_uuid` is supplied, appends that vault item's existing content to the returned content.
Requires read permission for the referenced vault item when `item_uuid` is supplied.


private_certificate_export
^^^^^^^^^^^^^^^^^^^^^^^^^^

`private_certificate_export(upload_uuid, import_content="", import_password="", item_uuid="")`

Reads private certificate material and returns `attributes` and PEM `private_content`.
If `item_uuid` is supplied, appends that vault item's existing content to the returned content.
Requires read permission for the referenced vault item when `item_uuid` is supplied.


vault_item_export
^^^^^^^^^^^^^^^^^

`vault_item_export(uuid, export_password="", export_format="")`

Exports a private SSH key, OpenPGP key, private certificate, or trusted certificates from an existing vault item as a string.
Requires read permission for the vault item.
Use `export_password` to encrypt the exported private material.
`export_format` selects the SSH key format; an empty value uses the default OpenSSH format.
For a private certificate, set `export_format` to `public` to export the certificate and its CA chain without the private key or CSR.


vault_item_part_delete
^^^^^^^^^^^^^^^^^^^^^^

`vault_item_part_delete(uuid, part_index)`

Deletes one part of a trusted certificate, private certificate, or pinned key vault item and returns the updated item properties.
`part_index` is a zero-based index into the item's parts.
Requires update permission for the vault item.


Certificate generation
----------------------

Both certificate generation methods require `common_name` and accept these optional parameters:

.. list-table::
    :header-rows: 1
    :widths: 25 15 60

    * - Parameter
      - Default
      - Description
    * - `size`
      - `3072`
      - Private key size in bits.
    * - `alternative_name`
      - `null`
      - Subject alternative names, for example `DNS:files.example.com,DNS:backup.example.com`.
    * - `constraints`
      - `""`
      - Basic certificate constraints.
    * - `key_usage`
      - `""`
      - Certificate key usage.
    * - `email`
      - `null`
      - Subject email address.
    * - `organization`, `organization_unit`
      - `null`
      - Subject organization and organizational unit.
    * - `locality`, `state`, `country`
      - `null`
      - Subject locality, state, and two-letter country code.
    * - `sign_algorithm`
      - `"sha256"`
      - Signature hash algorithm.


generate_csr
^^^^^^^^^^^^

`generate_csr(common_name, ...)`

Generates a new private key and certificate signing request (CSR).
Returns `attributes` and `private_content` containing the CSR and private key in PEM format.


generate_self_signed_certificate
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`generate_self_signed_certificate(common_name, ...)`

Generates a new private key and self-signed certificate.
Returns `attributes` and `private_content` containing the certificate and private key in PEM format.


Email
-----


send_email
^^^^^^^^^^

`send_email(to, subject, body, attachments=null)`

Sends an email through the default email client and returns `null` on success.
`to` is an array of recipient addresses; an empty array uses the client's configured recipients.
`subject` and `body` are strings.
`attachments` is an optional object mapping file names to Base64-encoded content.

For example, send a message using the configured default email client.
Replace the example recipient with the intended email address.

.. code-block:: json

    {
      "jsonrpc": "2.0",
      "id": 10,
      "session_id": "YOUR_SESSION_ID",
      "method": "send_email",
      "params": {
        "to": [
          "operator@example.com"
        ],
        "subject": "SFTPPlus API test",
        "body": "This message was sent using the Web Manager API."
      }
    }

A successful response is:

.. code-block:: json

    {
      "jsonrpc": 2.0,
      "id": 10,
      "result": null,
      "error": null
    }


Analytics dashboard
-------------------

Call `get_analytics_dashboard` with empty parameters to retrieve recorded activity from the default analytics resource for the last 7 days.
Pass `uuid` and `family` together to restrict totals, daily values, and comparisons to a service, location, transfer, or account.
The required `family` value for a selected UUID is `service`, `location`, `transfer`, or `account`.
This keeps histories separate when an account UUID matches a component UUID.
Omitting `uuid`, or using `null` or an empty string, includes recorded services and locations.
The optional `range` parameter accepts:

* `7d`: 7 days (the default).
* `14d`: 14 days.
* `31d`: 31 days.
* `6m`: 6 calendar months.
* `1y`: 1 calendar year.
* `2y`: 2 calendar years.

Transfer counters are excluded from these combined totals, daily values, and comparisons to avoid counting location activity again.
Passing a transfer UUID returns that transfer's own counters.
An unknown UUID returns an error if it matches neither a configured item nor recorded history.

Configured components and accounts without recorded activity return zero values.
Account results combine activity across services.
Recorded account history remains available by UUID until its retention period expires.
Deleted service, location, and transfer history is removed at the next metrics rollup.

It requires read permission for `/operation/resources/DEFAULT-ANALYTICS` and a running analytics resource.
This permission reveals aggregate activity and selected history for services, locations, transfers, and accounts, including accounts for which the administrator has no direct read permission.

Each metric has `enable_metrics_analytics` set to `true` or `false`, matching the running resource configuration.
When it is `false`, local history is unavailable.
The other fields contain zero values, including a zero-valued day for every date in the selected range, regardless of the requested UUID.
This setting does not affect Prometheus metrics.

The result contains these entries:

* `files_success`
* `files_failed`
* `bytes_sent`
* `bytes_received`
* `bytes_sent_success`
* `bytes_received_success`
* `bytes_sent_failed`
* `bytes_received_failed`
* `connections_total`
* `connections_active`
* `auth_success`
* `auth_failed`

The `bytes_sent` and `bytes_received` entries include both successful and failed operations; the outcome-specific entries separate them.

Each metric entry contains:

* `current`: the value for the selected server-local calendar date range, including today, ending at the request time.
* `previous`: the value for the immediately preceding interval, ending at the matching server-local time of day.
  For `7d`, `14d`, and `31d`, it spans the same number of calendar days.
  For `6m`, `1y`, and `2y`, it spans the same number of calendar months, which may have a different number of days from `current`.
* `days`: one object per calendar date in the selected range, with a `date` in `YYYY-MM-DD` format and a numeric `value`, including zero values for days without activity.
* `change_percent`: the comparison of `current` with `previous`; `null` when only the current period has activity, and `0` when both periods are empty.
* `enable_metrics_analytics`: whether local metrics history is enabled.

Dashboard date boundaries follow the server's local time zone.
Hourly aggregates start at UTC hour boundaries; their bucket start determines their local date when they become daily aggregates.
In time zones with fractional-hour UTC offsets, this can place activity near local midnight on an adjacent date.
Rollups do not make special adjustments for daylight saving changes.

Counts represent service and location operations; receiving a file and sending it are separate operations.

`connections_active` is a gauge: daily values show the highest observed active connection count, while `current` and `previous` are the peaks in their respective periods.
