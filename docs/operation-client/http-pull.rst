HTTP(S) file download operations
================================

Overview
--------

An `http-pull` location downloads content from a remote HTTP or HTTPS server for use as the source of a transfer.

It is designed for servers that do not provide a file listing or file attributes before a download request.
For all available options and their defaults,
see the :doc:`HTTP(S) file download configuration reference </configuration-client/http-pull>`.

For standard HTTP file transfer protocols, use a dedicated location,
such as WebDAV/SharePoint or Azure Files.

The `http-pull` location supports downloads only.
Contact support if you need to upload files to a remote HTTP endpoint.


.. _http-pull-requests:

Download requests
-----------------

In its simplest form, the location makes an HTTP `GET` request to a URL and transfers the response as a file.
For example, configure the location with::

    url = https://files.example.com/path/to/resource
    request_method = GET
    response_file_name = stock-results.xml

A URL can include a custom port::

    url = https://files.example.com:8443/path/to/resource

The location can also download the response to a `POST` or `PUT` request,
using an empty body, fixed text, or a local file as the request body.
Additional headers can be configured for these requests.

By default, the response is streamed directly to the transfer's destination without being stored locally.
When the destination is a local filesystem, the response is saved there as the destination file.


.. _http-pull-authentication:

Authentication
--------------

By default, `authentication_method = basic-authentication-scheme` uses the location's `username` and `password` for HTTP Basic authentication.
Leave the username empty when the remote server does not require authentication.

With `authentication_method = header`, `username` is the HTTP header name and `password` is its value.
The header is sent with both probe and download requests, without adding HTTP Basic authentication.

For example, set `username = X-API-Key` and save the API key as the location password.
For bearer authentication, set `username = Authorization` and save `Bearer YOUR_TOKEN` as the password.
Header authentication requires a nonempty, valid HTTP header name.

Use `request_headers` for additional headers that do not contain secrets.

Use HTTPS to protect credentials in transit.
For HTTPS connections, explicitly configure trusted certificate authorities and certificate revocation lists.
See :doc:`TLS client configuration <tls-client>`.
TLS options are ignored for an `http://` URL.

Connection checks
-----------------

Before transferring a file, the location checks authentication using `probe_method`,
which defaults to `HEAD`.
By default, this request uses the complete `url`, including its query string.
Set `probe_path` to check a separate endpoint::

    url = https://files.example.com/reports/latest?format=xml
    probe_path = /health?check=auth
    probe_method = GET

The probe uses the same scheme, hostname, port, headers, and TLS configuration as the download request.
In this example, only the probe uses `/health?check=auth`;
the download continues to use the path and query string in `url`.

A `POST` probe sends the configured fixed `request_body`.
When `request_body = seed-file`, it sends an empty body because the source file is not yet available.


.. _http-pull-request-bodies:

Configure request body content
------------------------------

A `POST` or `PUT` request can contain fixed text configured in `request_body`.
Leave this option empty to send an empty body.
A `GET` request requires an empty `request_body`.

For requests generated from local files, configure `request_body = seed-file`.
Each local file acts as the seed for a downloaded response:
its contents become the request body sent to the remote URL.
The transfer's `source_path` and `source_filter` select these local files.

File-based request bodies support both transfer modes.
With `streaming`, the response is sent directly to the destination.
The source filter applies only to seed file names in this mode.
With `store-and-forward`, each selected seed file must become stable before its request is sent,
and the complete response is stored locally before a transfer can process it.
For example, configure the location with::

    request_method = POST
    request_body = seed-file
    transfer_mode = store-and-forward
    response_file_name = report-{uuid}-{size}.xml

Configure the transfer's `source_path` to the local seed directory.
The same `source_filter` applies to seed file names in that directory
and response file names in the staging directory.
Include patterns for both, using `|` to match either pattern.
For example, to process JSON seeds and XML responses, configure the transfer with::

    source_path = /requests
    source_filter = *.json | *.xml

Each directory is watched separately, using the same filter.
The seed file is removed only after its response has been successfully published locally.
It is removed even if the response name does not match the filter;
the excluded response remains in the staging directory.
See :ref:`http-pull-seed-cleanup` for seed retention and response cleanup.


.. _http-pull-request-headers:

Additional request headers
--------------------------

The configured headers are sent with both authentication and download requests.
For example, add two headers with::

    request_headers =
        X-Stream-Type: reports
        Content-Type: application/octet-stream

The requests also contain standard headers required for HTTP operations:

* `Host`
* `User-Agent`
* `Content-Length`, when the request has a body
* `Authorization`, for Basic authentication or when the configured authentication header is `Authorization`


.. _http-pull-response-codes:

Successful response codes
-------------------------

The `response_code` option determines whether an authentication or download request succeeds.
It accepts a fixed code or a matching expression.
For example::

    response_code = 200 | 201

This accepts either `200` or `201`.
An expression such as `2*` accepts any code starting with `2`.
An empty value accepts every response code.

A response code that does not match is treated as a failure and triggers the applicable retry mechanism.
Download retries follow the transfer configuration.


.. _http-pull-transfer-modes:

Streaming and local storage
---------------------------

With `transfer_mode = streaming`, transfers start without storing the complete response locally.
The response size is unknown before the transfer and is reported as `0`.
For fixed or empty request bodies, both `source_path` and `source_filter` are ignored.
With `request_body = seed-file`, these options select the local request files instead.

Use `transfer_mode = store-and-forward` to download each response completely before making it available to transfers.
Stored responses expose their actual file sizes and use normal stability checks.
For fixed or empty request bodies, `source_filter` selects stored responses
and the transfer's `source_path` is ignored.
With `request_body = seed-file`, `source_path` selects the local seed directory.
The same `source_filter` selects both seeds and stored responses,
so its patterns must match both sets of file names.
See :ref:`http-pull-store-and-forward` for the download and cleanup lifecycle.


.. _http-pull-store-and-forward:

Store-and-forward lifecycle
---------------------------

Each location has a separate staging directory beneath the SFTPPlus installation directory.
The directory is created when the location starts in `store-and-forward` mode.
Its path is `run/http-pull-LOCATION_UUID`, where `LOCATION_UUID` is the location's UUID.
Allow enough free disk space for the downloaded responses.

Temporary downloads
~~~~~~~~~~~~~~~~~~~

HTTP downloads run independently of transfers that process stored responses.
All active transfers using the same stored HTTP location share one downloader,
with at most one active download per location.
The download delay is three times the shortest `changes_poll_interval` among their active watches.
For example, a shortest watch interval of 10 seconds gives a download delay of 30 seconds.
The first attempt waits for this delay.
Each completed attempt, including a failed or skipped attempt, starts a fresh delay before the next attempt.
Each transfer retains its own source filters, snapshot interval, and stability checks.
Starting or stopping a watch updates the shared download delay.
Stopping one watch leaves an active download running for the others;
stopping the last watch cancels the download.
The next download does not overlap an unfinished download.

This delay gives transfers time to detect and process stored responses.
It does not guarantee that every response is processed before the next download;
long stability periods, slow transfers, and retained responses can still cause name collisions.
Use a suitable :ref:`collision policy <http-pull-existing-responses>` or unique response names for these cases.

With `request_body = seed-file`, downloads are triggered by stable local seed files.
The location queues selected seeds and processes them one at a time.
When multiple watches select the same seed path, it is queued only once.
All transfers watching the location monitor the same stored response directory.
Each transfer selects responses using its own source filter.

After successful response headers are received, the response body is written in chunks to a temporary file named with a unique UUID:
`run/http-pull-LOCATION_UUID/pending/DOWNLOAD_UUID`.
The `pending` directory is excluded from source monitoring,
so transfers cannot read an incomplete response.

If the HTTP download fails, including when the connection closes before the complete body arrives,
the temporary file is closed and removed.
While downloading the response body, waiting 120 seconds without receiving data fails the download.
Each received chunk starts a fresh inactivity period, so active downloads can run longer than 120 seconds.
An inactivity timeout follows the same retry and location failure handling as other download errors.
Canceling a download also removes its temporary file.
No incomplete response is published in the `files` directory.

Download errors appear in the location's last error while retries are pending.
A successful download clears the last error.
Exhausting a source watch's download retries fails the shared location and stops all its watches.
If transfers sharing the location have different retry counts,
the first watch to exhaust its retries triggers the location failure.
Completed responses remain in local storage for processing after recovery.
See :ref:`recovering-failed-locations` for the manual recovery procedure.

Publishing completed responses
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After the complete body is received and both streams close successfully,
the location calculates the response filename and applies `response_overwrite_rule`.
The completed temporary file is renamed into `run/http-pull-LOCATION_UUID/files`.
There is no separate temporary copy left after publication.

Transfers monitor the `files` directory using their configured source filters and stability checks.
These filters apply to stored responses for every request body type,
including `seed-file`.
Transfers see the response's actual size in bytes.
A downloaded file is offered to transfers only after the configured stability period.
Changes detected during this period restart the wait,
and deleting the file cancels its pending notification.
This allows event handlers to modify or remove downloaded files before transfers process them.

By default, a new response cannot overwrite an existing file with the same name.
Use a unique filename template or configure a :ref:`collision policy <http-pull-existing-responses>`.
When a replacement must wait for an active transfer to finish,
it remains in `pending` until it can be published.
If publication fails, the temporary file is removed.

.. _http-pull-seed-cleanup:

Cleanup and retained files
~~~~~~~~~~~~~~~~~~~~~~~~~~

Configure `delete_source_on_success = Yes` on the transfer to remove a published response after successful delivery.
Otherwise, the response remains in `files` and is subject to the configured collision policy on later downloads.
This option controls stored response cleanup, including when the request used a seed file.
Responses excluded by a source filter also remain in `files`;
arrange for their removal when they are no longer needed.

With `request_body = seed-file`, the original seed is removed after its complete response is successfully published in `files`.
This happens before delivery to the destination and does not depend on `delete_source_on_success`.
The seed is also removed when the response is excluded by the source filter;
the completed response remains in `files`.
If the request or publication fails, the response is skipped, or the download is canceled,
the seed remains available for a later attempt.
A seed modified during the download is also retained so its new contents are not lost.

Published responses remain available after a location stop or server restart.
An unexpected process termination can leave temporary files in `pending` because normal cleanup cannot run.
These files are not resumed or published automatically on startup;
retain them for manual recovery or remove them when they are no longer needed.

Deleting the location configuration cancels its active download and removes empty staging directories.
It does not recursively delete stored data.
Any remaining pending responses, completed responses, or unrecognized files and directories are retained for manual recovery or removal.


.. _http-pull-response-names:

Response names and filtering empty responses
--------------------------------------------

The `response_file_name` option accepts a fixed name or a template.
For a fixed name, configure::

    response_file_name = stock-results.xml

The following placeholders are available:

* `{uuid}` generates a unique identifier for each response.
* `{size}` is the response size in bytes in `store-and-forward` mode,
  or `0` in `streaming` mode.
* `{now.*}` uses the current date and time,
  with the same :doc:`date and time placeholders used for destination path conversion </transfer/path-conversion>`.

In `store-and-forward` mode, date, time, and UUID values are fixed when the download starts.
The size is determined after the response has downloaded completely.

To generate a unique name containing the response size, configure the location with::

    transfer_mode = store-and-forward
    response_file_name = stock-results-{uuid}-{size}.xml

Configure the transfer to exclude empty responses with this filename template::

    source_filter =
        *.xml
        !*-0.xml

Responses excluded by the filter remain in the staging directory.
Arrange for their removal if they are no longer needed.
With `request_body = seed-file`, include the seed file pattern as well.
For example, to select JSON seeds and nonempty XML responses, configure::

    source_filter =
        *.json | *.xml
        !*-0.xml

The exclusion applies to both directories, so choose seed file names that do not match it.


.. _http-pull-existing-responses:

Handling existing responses
---------------------------

The `response_overwrite_rule` option controls what happens when a new response has the same name as an existing stored response.
It applies only to `store-and-forward` mode.
The transfer's separate `overwrite_rule` option controls existing files at the destination.

* `fail` keeps the existing response and reports a failed download when the names collide.
* `skip` keeps the existing response when names collide.
  When the template does not use `{size}`, an existing name prevents the HTTP download request.
  Skips are recorded as event `60088`, with the location-relative `path` and absolute host filesystem `real_path`.
* `overwrite` replaces the existing response only after the new response has downloaded completely and successfully.
* `timestamp-existing` adds a timestamp to the existing response's name,
  then publishes the completed new response under the configured name.
* `timestamp-new` keeps the existing response under its original name
  and adds a timestamp to the completed new response's name.

With `overwrite` or `timestamp-existing`, a completed new response waits while a transfer job is still processing the existing response.
This lets the transfer finish reading and removing its source before the new response is made available.

With `skip`, templates without `{size}` are checked before the HTTP request to avoid unnecessary downloads.
Templates containing `{size}` are downloaded to a unique temporary file first.
The final name uses the number of bytes actually received.
If that name already exists, the existing response is retained and the temporary file is removed.
All templates are checked again before publication to handle files created during the download.

An HTTP `Content-Length` header can announce the size before the body is received,
but it is not available for every response.
The filename uses the completed download's measured size rather than relying on this header.

Timestamp rules rename files only when names collide.
The timestamp is inserted before the extension,
for example `report.2000-01-03-00-00-00-000000-000.xml`.
If that name also exists, the final numeric suffix is increased until an unused name is found.


Confirming archived Orderful deliveries
---------------------------------------

The `orderful.AcceptTransactionDelivery` Python extension is designed to confirm Orderful inbox deliveries
after their downloaded JSON has been transferred and archived on the local filesystem.
The transfer destination can be any location; a local archive is required for confirmation.
Use `transfer_mode = store-and-forward` so delivery and archiving read the same downloaded response.

The extension automatically handles archive-success event `60026`.
Event ID filtering does not need to be configured; any configured event IDs are ignored.

Configure the extension event handler with::

    type = extension
    entry_point = python:chevah.server.extension.orderful.AcceptTransactionDelivery
    configuration = {
        "api_key": "YOUR-ORDERFUL-API-KEY",
        "trusted_certificates": "TRUSTED-CERTIFICATES-VAULT-UUID",
        "allowed_domain": "https://api.orderful.com",
        "retry_count": 2,
        "retry_delay": 10,
        "request_timeout": 15,
        "note": "Delivery successfully received by SFTPPlus."
        }

* `api_key` is required.
* `trusted_certificates` is required and identifies the vault item supplying
  the certificate authorities for HTTPS verification.
  Certificate and hostname verification remain enabled.
* The optional `allowed_domain` restricts confirmation requests to one scheme and hostname
  and defaults to `https://api.orderful.com`.
  Matching ignores case and requires the exact scheme and hostname; subdomains are not included.
  An archive containing a confirmation URL with a different scheme or hostname fails validation before any requests are sent.
  HTTPS is required for production endpoints.
  For the local mock, explicitly configure `http://localhost` or a loopback address such as `http://127.0.0.1`.
  Do not include a port, path, credentials, or wildcard in this value.
* The optional `note` is sent to Orderful with each delivery confirmation.
  Its default is `Delivery successfully received by SFTPPlus.`
* The retry and timeout settings are optional; the example above shows their default values.

After a file is archived locally, the extension reads and validates its transactions before dispatching confirmation requests.
Empty inbox archives are skipped.
Archive reading or validation errors are reported immediately without retries.
The worker confirms each prepared transaction with Orderful.

SFTPPlus allows a maximum of 10 minutes to process the delivery confirmations for one inbox response.
An Orderful inbox response contains at most 100 transactions,
which should fit within this limit when requests complete without errors or slow network connections.
Errors, retries, or slow requests can exceed this limit and cause the event handler to report a timeout.

The extension emits the following events:

* `20201`: A transaction was successfully confirmed, including the number of retries needed.
* `20202`: A transaction could not be confirmed after its attempts.
* `20174`: The overall Orderful operation failed, including archive reading or validation failures.

After a delivery exhausts its retries, remaining transactions in the archive
are attempted once without retries.
Success and failure events for individual transactions are still emitted.
The first failure is reported through the event handler's normal error handling
and recorded in its last error when no more specific error is already set.
