Release Notes
=============

This page lists the changes for SFTPPlus version 6.

For compatibility changes and upgrade instructions, see :doc:`Upgrading to SFTPPlus 6<./upgrade>`.

Release notes for earlier major versions are available below.

..  toctree::
    :maxdepth: 1

    release-notes-v5
    release-notes-v4
    release-notes-v3
    release-notes-v2
    release-notes-v1

.. release-notes-start

Version 6.3.0, 2026-12-07
-------------------------


Security Fixes
^^^^^^^^^^^^^^

* Entra ID now supports mapping file transfer groups and administrator roles
  using only cloud group object IDs, avoiding unintended access through
  matching group names. Existing users are encouraged to migrate their group
  and role configurations to ID-only mapping.
  [server-side][entra-id] [#7525]
* Incoming AS2 requests now require `AS2-From` to match the authenticated partner
  profile's AS2 identifier. A valid HTTP Basic login cannot use a different AS2
  identity.
  [server-side][as2] [#7705]
* The `mlkem768x25519-sha256` SSH key exchange is now supported and included
  in the `secure` cipher list for SFTP and SCP services.
  [server-side][sftp][scp] [#7762]
* Role permissions now enforce stricter target and wildcard rules. Unsupported
  patterns are rejected to prevent deny rules from being bypassed.
  [manager] [#7768]
* The bundled Python runtime is updated to version 3.14.10 and Twisted to
  version 26.10.0. [#7781]
* HTTP/HTTPS services and the Web Manager now safely handle oversized suffix
  byte ranges, preventing unauthenticated requests from leaving responses
  unfinished and keeping files open.
  File responses also release their resources and close the connection after
  unexpected streaming errors.
  [server-side][http][manager] [#7815]
* Disabled OS accounts configured in SFTPPlus are now rejected when filesystem
  access uses the service account.
  [server-side] [#7828-2]


New Features
^^^^^^^^^^^^

* You can now activate or suspend all transfers from Web Manager and choose
  whether enabled transfers start automatically with the server. This makes it
  easier to pause transfers for upgrades and migrations.
  [client-side] [#3248]
* The new `ftps_require_data_shutdown` option detects FTPS uploads that end
  without client TLS shutdown and reports them as failed with event `10079`.
  It is enabled for new FTPS services created through the Web Manager.
  [server-side][ftps] [#3412]
* Web Manager now shows active server-side connections on the dashboard and for
  each service and account, including their duration, remote address, and
  authenticated user when known.
  [manager] [#4241]
* SFTP locations can now emit protocol debug events to help diagnose connection
  and file transfer problems.
  [client-side][sftp] [#4372]
* The file dispatcher can now create all missing destination folders using
  `create_destination_folder = all`
  [event-handler] [#5025]
* Groups can require uploads to use temporary file names until the transfer
  finishes.
  [server-side] [#5490]
* The Web Manager now provides an active connections report with filtering,
  sorting, and actions to close selected connections.
  [manager][server-side] [#6628]
* The Web Client provides documented color variables for
  customizing the light and dark themes to match your organization's branding.
  [server-side][http][https] [#6716]
* AS2 partners now have independent incoming credentials and receive folders,
  without requiring file transfer accounts.
  [server-side][as2] [#7334]
* You can now define delegated accounts and administrators with access
  permissions managed in SFTPPlus and authentication provided by Google
  Identity.
  [server-side][google-identity] [#7525]
* The Web Manager dashboard now shows recorded file transfer activity
  charts.
  [manager][analytics] [#7642]
* Prometheus metrics now report identity and status for configured services,
  locations, transfers, resources, authentications, and event handlers.
  Connection and authentication activity covers services and locations.
  File and byte activity covers services and locations.
  Byte counters separate successful and failed file operations.
  [server-side][client-side][analytics] [#7646]
* AS2 partner profiles now manage receive certificates, HTTP authentication
  requirements, and asynchronous MDN HTTPS trust. Existing account AS2 settings
  are migrated to partner profiles, preserving incoming credentials and receive
  paths.
  [server-side][as2] [#7705]
* AS2 locations now use dedicated local and partner profiles, allowing multiple
  locations to share identities, certificates, and connection settings.
  Existing AS2 locations are migrated automatically.
  [client-side][as2] [#7706]
* HTTP and HTTPS services now select a local AS2 profile for receiving files.
  Existing services are updated automatically while their receiving settings
  remain in place.
  [server-side][as2] [#7740]
* HTTP and HTTPS services can receive files in an account's home folder through
  raw POST requests at a dedicated URL, alongside existing AS2 and multipart
  uploads.
  [server-side][http] [#7749]
* Administrators can choose from multiple OpenID Connect authentication methods
  on the Web Manager login page, including multiple methods from the same
  provider.
  [manager] [#7758]
* Configuration files now record their version so SFTPPlus can apply the
  required migration steps during updates. To return to an older release,
  restore its configuration backup.
  [manager] [#7783]
* SharePoint Online locations support Azure Workload Identity.
  [client-side][sharepoint] [#7796-1]
* Entra ID user authentication supports Azure Workload Identity.
  [server-side][entra-id] [#7796-2]
* Email clients can send messages through Microsoft Graph using Entra ID client
  secrets or Azure Workload Identity.
  [client-side][smtp] [#7796]
* HTTP pull locations now support authentication headers whose secret values
  are managed as location passwords.
  [client-side][http] [#7804-1]
* Python event handler extensions can now preserve completed result events
  while reporting a failure using `RuntimeError(events, error)`. [#7804-4]
* HTTP pull response file names now support unique identifiers and timestamps
  in both streaming and store-and-forward modes. Response sizes are available
  in store-and-forward mode and use zero in streaming mode.
  [client-side][http] [#7804-7]
* AS2 partner profiles can now manage sending files through an associated
  location and transfer, with configuration validation in the Web Manager.
  [client-side][as2] [#7808]
* Added `authentication-success` and `authentication-failure` event groups for
  filtering and routing authentication activity in event handlers and the
  Activity Log. [#7810]
* Administrators can view database event handler storage usage and reclaim
  unused disk space from the Web Manager or administration API.
  [event-handler] [#7813]
* OS authentication can now be restricted to file-transfer accounts explicitly
  configured in SFTPPlus, providing control over which OS users can connect.
  [server-side][os-authentication] [#7828]
* The Web Manager activity log can now refresh automatically, making it easier
  to follow new events while investigating server activity.
  [manager] [#7844]


Defect Fixes
^^^^^^^^^^^^

* IP geolocation now uses IPinfo Lite to improve the country and ASN information
  used by activity logs and source IP access rules.
  [manager] [#4003]
* SharePoint downloads now reject HTTP error responses instead of saving their
  contents as successfully downloaded files.
  [client-side][sharepoint] [#4241]
* The Web Manager now saves the selected destination folder creation rule
  correctly for file dispatcher event handlers.
  [manager][file-dispatcher] [#5025-1]
* TLS services no longer report handshake failures for connections that close
  without sending TLS data, including direct TCP probes and PROXY protocol v2
  health checks.
  [server-side][ftps][https] [#5126]
* Email delivery failures now report when the email resource cannot start,
  including failures during password recovery and test email delivery. [#5557]
* Administratively closing an HTTP multipart upload interrupts unfinished uploads
  on the same HTTP connection. Uploads on other connections in the same session
  can now finish normally.
  [server-side][http] [#6628-1]
* Fixed error handling for interrupted AS2 multipart uploads containing signed
  or compressed content. An unexpected end of a multipart part no longer raises
  an internal `AttributeError` instead of recording the transfer error. [#6628]
* Web Client folder uploads can reuse existing directories for accounts without
  folder creation permission.
  [server-side][http] [#6932-2]
* Active HTTP and HTTPS downloads keep their sessions alive while file data is
  sent, including ZIP downloads. This prevents sessions from expiring during
  long transfers.
  [server-side][http][https] [#7384]
* OpenID Connect limits pending sign-ins per source IP address to prevent one
  client from exhausting the shared login capacity.
  [server-side][openid-connect] [#7525]
* LDAP authentication startup errors now include the reason a TLS certificate
  was rejected.
  [server-side][ldap] [#7572]
* Changing the server's default private certificate now marks components that
  inherit it as requiring a restart.
  Previously, switching to a different certificate could leave those components
  using the old certificate without indicating that a restart was required.
  This bug was introduced in version 6.0.0.
  [server-side][client-side][https][ftps] [#7706]
* SCP downloads no longer close prematurely, preventing intermittent failures
  and incomplete downloaded files.
  [server-side][scp] [#7709]
* Role permissions for event handlers and vault items now use documented
  hyphenated family names. Existing `event_handlers` rules are converted when
  the configuration is loaded.
  [manager] [#7768]
* Custom UUIDs are now validated when creating configuration components.
  Invalid IDs could disrupt administration of the affected component without
  crashing the application. Creating such an ID requires administrator access.
  This issue was introduced in version 4.14.0, when the manager API began
  accepting custom UUIDs.
  [server-side][manager] [#7773]
* Password-protected PEM private keys can now be imported from files into
  private certificate vault items.
  Private key validation failures now include pending OpenSSL error details
  to help diagnose intermittent import failures.
  [manager] [#7792]
* FTP transfers now retry refused passive data connections on the next snapshot
  instead of stopping with an error.
  Running transfers now also retry failed source directory listings when
  restarting monitoring after a source location reconnects.
  [client-side][ftp][ftps][ftpse][ftpsi] [#7818-1]
* FTPS transfers no longer report delayed TLS handshake timeout or internal
  error events after a passive data connection has already failed.
  Failed passive data connections no longer disrupt queued FTP commands.
  [client-side][ftp][ftps][ftpse][ftpsi] [#7818-2]
* The Web Manager key and certificate selectors now list only saved, valid
  vault items. Unsaved SSH or PGP keys no longer prevent editors from opening,
  and unsaved certificates and pinned keys are no longer offered for selection.
  [manager] [#7818]
* OS users explicitly configured in SFTPPlus now retain their assigned groups
  when filesystem access uses the service account. [#7828-1]
* Cluster controllers now accept security policy events from nodes without
  reporting an invalid event JSON error. [#7851-1]
* The Linux and macOS installers now allow updates to release candidates
  when `--force` is provided.
  Self-extractable installers also work when the extraction directory contains
  packages from other versions. [#7851]
* Last-login reports on the cluster controller now include successful logins
  from all nodes. [#7853]


Deprecations and Removals
^^^^^^^^^^^^^^^^^^^^^^^^^

* Source filters now define multiple simple glob expressions on separate lines.
  Existing simple glob filters using `|` are migrated automatically.
  Explicit expressions retain their existing syntax. [#6244]
* HTTP session timeout event `40015` is replaced by event `40037`, with timeout
  information in its `reason` field. Update event filters and integrations that
  depend on event `40015`. [#6628]
* Cluster nodes must provide an instance name when logging in to the cluster
  controller. Upgrade the controller and all cluster nodes together; older
  nodes cannot authenticate to an upgraded controller. [#7646]
* Analytics now always starts with SFTPPlus and manages the activity database.
  The separate SQLite resource has been removed, and its path setting is
  migrated to `analytics_database_path` in the analytics resource.
  Existing activity records are retained. The old default database moves to
  `configuration/analytics.db3`; custom paths remain as configured. [#7697]
* AS2 receiving now uses partner profiles instead of file transfer accounts,
  including accounts returned by external authentication methods. Configure
  incoming credentials and a receive path on an AS2 partner profile.
  The account `as2_trusted_certificates` and group
  `as2_require_http_authentication` options are removed. Existing values,
  including inherited authentication requirements, are migrated to partner
  profiles. [#7705]
* AS2 locations no longer provide the configuration Test action.
  Use a transfer to send a file and verify AS2 delivery and receipt handling.
  [client-side][as2] [#7706]
* The first-generation Web Client is no longer available. HTTP and HTTPS
  services configured for `ui-gen-1` automatically use `ui-gen-2` instead. [#7762]


Version 6.2.1, 2026-10-23
-------------------------


Security Fixes
^^^^^^^^^^^^^^

* SFTPPlus's bundled Mozilla Root CAs no longer include emSign ECC Root CA - G3, following the compromise of intermediate certificate authority keys.
  [client-side][https] [#7731]


New Features
^^^^^^^^^^^^

* AS2 receive audit logs now identify the trusted certificate used to verify
  a file signature and the private certificate used to decrypt a file by
  their vault identifiers.
  [server-side][as2] [#5384]
* AS2 MDN validation now accepts double quotes around MIC algorithm names,
  improving compatibility with AS2 partners that return this format.
  [client-side][as2] [#5591]
* The Web Manager now provides a guided table for source IP filtering in
  accounts, groups, administrators, roles, security policies, and cluster pools.
  Rules are validated before they are added, and CIDR values are automatically
  converted to network addresses.
  Source IP rules in account, group, administrator, and role summaries are now
  displayed on separate lines.
  [manager] [#5729]
* Successful AS2 responses now consistently return HTTP 200 to improve
  compatibility with other AS2 implementations.
  The previous HTTP 201 response was also correct, but some implementations
  did not accept it.
  [server-side][as2] [#6482-1]
* AS2 transfers now archive received MDN receipts alongside files in the success
  or failure archive.
  [client-side][server-side][as2] [#6482]
* The Web Manager now provides separate fields for the login information link,
  title, and message.
  [manager] [#6853]
* The third-generation Web Client now displays files and folders in a table,
  with folder navigation, breadcrumbs, and light and dark themes.

  Expired sessions return to login without a browser authentication prompt.
  Missing paths display an error in the third-generation interface.
  Signing in after opening a direct link returns to the requested path.
  Browser links use paths from the site root; older `/home/` links redirect
  to the new addresses.
  [server-side][https] [#7043]
* Source IP filters now accept country codes and autonomous system numbers.
  Administrators can update the GeoIP database and inspect its entries using
  new administrative commands.
  [server-side][client-side] [#7582]
* Transfers can now convert UTF-16 and ISO-8859-15 text files to UTF-8 with a
  byte order mark (BOM).
  [client-side] [#7720]
* HTTP-pull locations now include configured headers in authentication requests.
  You can set a separate authentication path on the same server and choose
  the HTTP method when needed.
  [client-side][http] [#7754]


Defect Fixes
^^^^^^^^^^^^

* Web Client and Web Manager services on different ports of the same hostname
  can now be used at the same time without disrupting each other's sessions.
  [server-side][https][manager] [#5299]
* AS2 transfers now accept signed files when the requested receipt signature
  uses a different digest algorithm from the file signature.
  [server-side][as2] [#5364]
* Certificate vault identifiers now change when a certificate is renewed
  with the same public key, making audit records distinguish each certificate.
  [server-side][vault] [#5384]
* The Web Manager clears the restart warning when a component fails to restart.
  [manager] [#5505]
* AS2 transfers requiring a private certificate are now rejected with a clear
  server log message when no certificate is configured, instead of failing with
  an internal server error.
  [server-side][as2] [#5583]
* Concurrent AS2 uploads with the same filename no longer interfere with each
  other. The last upload to finish replaces the destination file.
  [server-side][as2] [#6082]
* AS2 transfers now support sending empty files.
  [client-side][server-side][as2] [#6482]
* Transfers converting text to UTF-16 now write the byte order mark only once
  at the start of the destination file.
  [client-side] [#7720]


Version 6.1.2, 2026-10-13
-------------------------

Version 6.1.0 released on 2026-10-09, and 6.1.1 were released on 2026-10-12,
as a release candidate.


Security Fixes
^^^^^^^^^^^^^^

* HTTP/HTTPS services configured to receive forwarded requests via a reverse
  proxy now reject direct OpenID Connect login requests that lack the required
  proxy origin headers, even when a `Referer` header is present.
  To support both direct and proxied access, configure two separate services:
  one with `client_forwarded_header` empty for direct access, and another with
  forwarded headers configured for access through the reverse proxy.
  [server-side][entra-id][okta][https] [#5782]
* Tracebacks are now excluded from event data and default email, log, and
  webhook output to prevent disclosure of sensitive information.
  All event handler templates can explicitly include tracebacks using `{tb}`.
  Event handling also uses less memory by generating JSON data only on demand.
  [server-side][client-side] [#7684]
* Vault items now report an error whenever parsing produces no usable content.
  Previously, trusted certificate and pinned key items created from nonempty
  input without usable PEM content could silently disable TLS server identity
  verification, allowing an untrusted server to be accepted.
  [client-side][ftps][https] [#7698]


New Features
^^^^^^^^^^^^

* The Web Manager now stores a preferred color theme for each administrator
  and applies it automatically after login.
  The preference is available on the administrator's settings page.
  Theme changes are saved automatically after 15 seconds without further
  changes, while preserving other pending configuration edits.
  [manager] [#2174]
* A Helm chart is available as an option for installing SFTPPlus on Kubernetes.
  [server-side][kubernetes] [#3036]
* Administrators can configure the SSH receive window and maximum packet size
  for each SFTP and SCP service to improve uploads over high-latency connections.
  The receive window now defaults to 2 MiB instead of 128 KiB.
  [server-side][sftp][scp] [#4654]
* Cluster nodes now advertise their configured node name, or the local hostname
  when no name is configured, during synchronization with the controller.
  [server-side][cluster] [#5461]
* Standard output and local file event handlers now support Logfmt output.
  [server-side][client-side][logs] [#5786]
*  Missing event data fields no longer interrupt text or CSV logging.
   [logs] [#5786]
* The Web Manager now provides permission selectors and an ordered path rule
  table for configuring account and group file access.
  [manager] [#5790]
* The Web Manager now exports Prometheus metrics for process start time,
  application metadata, resource usage, and reactor delay at `/metrics`.
  [manager][kubernetes] [#6292]
* The Web Manager activity log now shows the estimated country and network
  organization for public IP addresses in newly recorded events.
  [manager] [#6423]
* Application authentication can now continue to another authentication method
  when an account belongs to none of its allowed groups.
  [server-side] [#6487]
* Transfers can be scheduled on the 28th through 31st or on the last or
  second-last day of each month. Days absent from a month are skipped.
  [client-side] [#7019]
* Certificate expiration warnings now cover AS2 private and partner certificates
  configured for accounts, services, and locations, as well as TLS certificates
  used by locations, resources, authentications, and event handlers.
  [manager] [#7585]
* The Web Manager group configuration now provides a list for adding and removing
  home folder structure directories.
  [manager] [#7615]
* The Web Manager provides a virtual folder editor for accounts and groups,
  with separate virtual and local paths and a local filesystem browser.
  [manager] [#7617]
* Account and group permissions are now configured separately using
  `default_permissions` and `path_permissions`.
  [server-side] [#7618]
* Azure BLOB and Azure Files locations, and Exchange Online locations, can now
  authenticate using Azure Workload Identity. Kubernetes deployments can access
  these services without storing a client secret or storage access key.
  [client-side][kubernetes] [#7629]
* Transfer schedules can now be configured in the Web Manager using start and
  stop actions, day selections, and a time picker.
  [manager] [#7679]
* Events now include a severity level and a peer address shortcut.
  New standard output loggers use these fields in their default Logfmt output
  for easier integration with Grafana and Loki.
  [logs][kubernetes] [#7686]
* Cluster nodes can now test their controller connection and configure trusted
  certificates directly during initial setup or from the synchronization
  resource in Web Manager.
  [cluster][server-side] [#7698]
* The Web Manager can export the full public certificate chain without the
  private key, and export or copy all trusted certificates. Pasted PEM content
  with whitespace around each line is accepted.
  [manager] [#7700]


Defect Fixes
^^^^^^^^^^^^

* AS2 uploads no longer fail with `Context was already finalized` when a
  transfer pauses and resumes.
  [client-side][as2] [#5591]
* Web Client browser requests that fail during processing now return to the
  login page instead of displaying a plain error page. JSON requests receive
  an internal server error response in JSON format.
  [server-side][https] [#5782]
* Reduced CPU usage when viewing component status and configuration.
  [manager] [#7547]
* Monitoring large folders is faster when the location does not provide file
  identifiers.
  [client-side] [#7681-1]
* Event handlers use less CPU when formatting timestamps and CSV log entries.
  [logs][event-handlers] [#7681]
* Services now release their listening ports when startup fails, allowing them
  to restart after the configuration is corrected.
  [server-side][ftp][sftp][https] [#7702]


Deprecations and Removals
^^^^^^^^^^^^^^^^^^^^^^^^^

* The event handler `servers` filter is replaced by `pool_uuids`. Existing
  configuration values are migrated automatically.
  [event-handlers] [#5461]
* Log messages no longer contain newline characters. Carriage returns and line
  feeds are replaced with spaces, with each CRLF pair replaced by a single space.
  [logs][event-handlers] [#5786]
* The implicit `No` default for account `create_home_folder` has been removed.
  Accounts without this setting now inherit their primary group's value.
  [server-side] [#6487]
* Python API extensions now receive read-only event data in
  `getConfiguration()`. Extensions that change data there must create a copy.
  The worker's `handle()` method still receives a mutable event copy.
  [api][event-handlers] [#7681]
* Account information is no longer included in `data.avatar` or `{data_json}`.
  The `{data.avatar}` and `{data.avatar.ATTRIBUTE}` placeholders are no longer
  available. Use `{account}` and `{account.ATTRIBUTE}` instead, for example
  `{account.name}`. Existing handler INI templates are automatically migrated.
  [event-handlers] [#7684-1]
* Tracebacks are no longer included in event data or `{data_json}`, including
  email templates. Use `{tb}` to explicitly include a traceback.
  Serialized events no longer include the legacy empty `data_json` field.
  The `{data_json}` placeholder remains available in event handler templates.
  [event-handlers] [#7684]


Version 6.0.0, 2026-09-18
-------------------------


Security Fixes
^^^^^^^^^^^^^^

* The embedded Python version used by SFTPPlus was updated to version 3.14.7. [#7471]
* The OpenSSL library was updated to version 4.0.1. [#7504]


New Features
^^^^^^^^^^^^

* The Web Manager now provides light and dark theme controls.
  The browser remembers the selected theme across sessions.
  [manager] [#5602]
* The Web Manager and management API now show the signature algorithm,
  certificate SHA-256 fingerprint, and public-key SHA-256 fingerprint for
  certificates.
  [manager] [#7526]
* The Web Manager now warns Internet Explorer 11 users that their browser is no
  longer supported and directs them to SFTPPlus version 5 when IE11 is required. [#7565]
* Cluster nodes are now configured in pools that share a name, password, and
  configuration. Web Manager uses pool names when configuring cluster access.
  Existing `cluster-nodes` sections are automatically migrated to
  `cluster-pools`, and the node synchronization `username` option is migrated
  to `pool_name`.
  An optional `node_name` setting is available and defaults to empty. [#7577]


Defect Fixes
^^^^^^^^^^^^

* The Web Manager API now checks vault-item read permissions when including
  an existing vault item's content in a pinned-key import. [#7597]


Deprecations and Removals
^^^^^^^^^^^^^^^^^^^^^^^^^

* Service configuration returned by the Web Manager JSON-RPC API is now flat.
  Integrations must read and update protocol options directly on the service,
  without the nested `configuration` object or `configuration/` path segment.
  Existing INI configuration files are unchanged. [#2599]
* The event handler `groups` configuration option was renamed to `event_groups`
  to distinguish it from account groups.
  Existing configurations are automatically migrated without changing event
  filtering behavior. If both options are configured, `event_groups` is used. [#6521]
* On Linux, the IBM MQ C client and Microsoft Purview SDK libraries are now
  available in a separate extra-connectors archive.
  IBM MQ locations and Microsoft Purview event handlers report a clear
  installation error when their extra-connectors files are missing.
  Windows packages continue to include both connectors.
  See the version 6 upgrade guide for connector installation and startup
  configuration instructions. [#7165]
* SSL v3 is no longer supported. [#7471-1]
* You can no longer generate Certificate Signing Requests
  or self-signed certificates using the SHA-1 algorithm. [#7471]
* The Web Manager service no longer supports Internet Explorer 11.
  Use Firefox, Chrome, Edge or other modern web browsers.
  Microsoft ended support for Internet Explorer 11 in 2022.
  [manager] [#7565]
* The Python API for extending LDAP authentication has been removed,
  including the `extension_entry_point` and `extension_configuration` options.
  Custom LDAP extensions and the bundled extension for validating TOTP codes
  using secrets stored in LDAP are no longer supported.
  Before upgrading, replace any authentication checks provided by these
  extensions and remove the obsolete configuration options.
  LDAP servers that validate TOTP codes themselves remain supported. [#7575]
* The obsolete `legacy-webadmin` HTTP event format has been removed.
  Event handlers configured with this format fail to start with an unknown
  format error. [#7590-1]
* HTTP authentication methods and HTTP event handlers now accept a single URL.
  Support for fallback URLs has been removed. Existing comma-separated URL
  lists are automatically migrated to their first value; all remaining values
  are discarded. HTTP event handlers continue to support retrying that endpoint
  using `retry_count` and `retry_increase`. [#7590]
* The `deny-username` and `ip-time-ban` authentication methods are no longer
  supported. Their settings are migrated to the default security policy,
  preserving values already configured in that policy. The default legacy
  sections and their authentication references are removed. Other legacy
  sections remain as disabled placeholders. Services using a custom security
  policy must have the corresponding restrictions configured in that policy. [#7591]
* The `anonymous` authentication method is no longer supported. Existing
  anonymous authentication configurations remain as disabled placeholders.
  Use an application account with a password for file transfer access. [#7596]
