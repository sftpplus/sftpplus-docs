HTTP File Transfer Service API
==============================



API Standards and Styles
------------------------

The HTTP file transfer service provides a set of different APIs
for managing files.

Some of the APIs are well standardized and documented by a multi-vendor group,
while others are just design principles without any standardization body.

The following variants of HTTP APIs are available:

* OpenAPI RESTful with JSON representation (not JSON-RPC).
* WebDAV, DAV Compliance Class 1, which is well-standardized.
* GET and POST with HTML integration, for managing files via any web browser.
* Raw POST file uploads through an optional dedicated URL prefix.

The OpenAPI 3.1 file is available at the following URL `/__chsps__/openapi.yaml`.
You can test the SFTPPlus OpenAPI using the following URL `/__chsps__/openapi.html`.
The URLs are relative to the SFTPPlus HTTP or HTTPS servers.

To have SFTPPlus respond via the JSON API, make the request using the
`Accept: application/json` header in your client.

Regardless of the used API,
URLs for folders should always end with a trailing forward slash (/).
Any URL without a trailing forward slash is considered a file URL.

..  note::
    Avoid using names that contain '# ? &' characters for files and folders.
    They can be handled by HTTP clients as URL query or fragment parts.

The JSON, WebDAV, and HTML APIs are mapped to the same URL space.
This means that you can mix these APIs by making requests for different API types for the same URL.
Raw POST uploads use a separate URL prefix configured by the administrator.

Example of request headers::

    > GET /home/ HTTP/1.1
    > Host: acme.com:18080
    > Authorization: Basic dXNlcjpwYXNz
    > User-Agent: curl/7.53.1
    > Accept: */*
    > Content-Type: application/json; charset=utf-8

When responding to path-related requests, the response will contain the
following additional headers:

* ``server`` - Server name and version.
* ``server-path`` - Server path associated with the request.
  Making FTP or SFTP requests using this path will generate a request for the
  same file/folder.

Example of valid headers for a response::

    < HTTP/1.1 200 OK
    < Date: Sun, 14 May 2017 14:33:47 GMT
    < Server-Path: /
    < Content-Length: 350
    < Content-Type: application/json; charset=utf-8
    < Server: SFTPPlus/3.20.1
    < Set-Cookie: ACME_HTTP_SESSION=details_here; Path=/

This section of documentation is focused on available HTTP methods
and the format of requests and responses, as used by developers working
on integrating external processes with SFTPPlus.

The `__chsps__` URL fragment referenced in the sections below is used for
URL namespaces which overlap with the files of an SFTPPlus account.
This fragment's peculiar name was chosen to minimize the risk of
conflicts with file and folder names from an SFTPPlus account home path.


Response Content Type
---------------------

Responses sent by the HTTP file transfer service can be in HTML or JSON
format.

The default format is JSON.

HTTP `content negotiation <http://en.wikipedia.org/wiki/Content_negotiation>`_
is a complex mechanism.

To generate the response in HTML format,
you will need to either set the `Accept` or `Content-Type` header to
`text/html`.

As long as the content type of your request is
`application/json; charset=utf-8`,
the response will also be JSON-formatted and UTF-8 encoded.


Authenticating Requests
-----------------------

The HTTP file transfer service is designed to be used from any web browser,
including both modern and old browsers, as well as those with
disabled JavaScript or blocked cookies.

For modern web browsers with cookies enabled,
cookie-based authentication is used. This is persistent across multiple
requests.


Basic Authentication
^^^^^^^^^^^^^^^^^^^^

The HTTP file transfer service also supports Basic Authentication,
as defined in `RFC 2617 <http://www.ietf.org/rfc/rfc2617.txt>`_.

This is used for browsers that do not support or block
JavaScript or cookies.

Basic Authentication is also suitable for non-interactive usage
outside of a browser.

For example, when using the cURL command.
Each cURL request will trigger a new authentication call and
there is no need to make a special request for the HTTP service login page.

Basic authentication is less suitable for multiple requests
made as part of a transaction.
For such a scenario, we recommend using session-based authentication.

To get the list of all files and folders for user ``JohnD``, using the
JSON format::

    curl -u JohnD \
        -H "Accept: application/json" \
        https://localhost:10443/home/

    > {"content": [{"is_directory": true, "name": "test", "modified": 151476...

For requests with invalid credentials, the response will redirect to the
login page. Here we have the HTML format of the response.::

    curl -u JohnD -H 'Accept: text/html' \
        https://localhost:10443/home/

    < HTTP/1.1 302 Found
    < Content-Type: text/html; charset=utf-8
    < WWW-Authenticate: basic realm="Web files access"
        <html>
            <head>
                <meta http-equiv="refresh" content="0;URL=/__chsps__/login">
            </head>
            <body bgcolor="#FFFFFF" text="#000000">
            <a href="/__chsps__/login">Click here to continue.</a>
            </body>
        </html>


Session Authentication
^^^^^^^^^^^^^^^^^^^^^^

To use session authentication with our API, you will first need to
create a session token.
It can be requested as an URL-encoded form value or as JSON.

An URL-encoded request and the corresponding JSON response::

    curl --data 'username=JohnD' --data 'password=my-secret' \
        -H 'Accept: application/json' \
        https://localhost:10443/__chsps__/login
    > Content-Type: application/x-www-form-urlencoded

    < HTTP/1.1 200 OK
    < Content-Type: application/json
    {"results": [{"session": "8539cc3e424c0040bd87fba41e106d0c"}]}

A JSON-formatted request and the corresponding response::

    curl -H 'Content-Type: application/json' \
        -X POST \
        -H 'Accept: application/json' \
        -d '{"username":"JohnD","password":"my-secret"}' \
        https://localhost:10443/__chsps__/login

    < HTTP/1.1 200 OK
    < Content-Type: application/json
    {"results": [{"session": "8539cc3e424c0040bd87fba41e106d0c"}]}

If you don't specify that you want the response as JSON, the session will be returned in a web-browser compatible `Set-Cookie` header.
The cookie name is `SESSION-<percent-encoded service UUID>`.
The service UUID is UTF-8 percent-encoded so services with different UUIDs have different cookie names.
For a service with UUID `https-service-uuid`, the response looks like this::

    curl --data 'username=JohnD' --data 'password=my-secret' \
        -H 'Accept: application/json' \
        https://localhost:10443/__chsps__/login
    > Content-Type: application/x-www-form-urlencoded

    < HTTP/1.1 302 Found
    < Content-Type: text/html; charset=utf-8
    < Set-Cookie: SESSION-https-service-uuid=cbd162; Path=/; Secure; HttpOnly; SameSite=strict

For failed requests, the response might look as follows::

    curl -u JohnD \
        -H 'Accept: application/json' \
        https://localhost:10443/__chsps__/login

    < HTTP/1.1 401 Unauthorized
    < Content-Length: 175
    < Content-Type: application/json
    {"errors": [{"message": "You are not authenticated. Please try again
    using valid credentials or contact the system administrator for more
    details.", "title": "Unauthorized"}]}

Once you get the ID of the authenticated session, you can use it to make a
request with the `Authorization` headers, as exemplified below::

    curl -H 'authorization: session YOUR-SESSION-ID' \
        -H 'Accept: application/json' \
        https://localhost:10443/home/

    < HTTP/1.1 200 OK
    < Content-Type: application/json
    {"content": [{"is_directory": true, "name": "test", ....

When a session ID is no longer valid, the response will be::

    curl -H 'authorization: session YOUR-SESSION-ID' \
        -H 'Accept: application/json' \
        https://localhost:10443/home/

    < HTTP/1.1 401 Unauthorized
    < WWW-Authenticate: basic realm="Web files access"
    < WWW-Authenticate: session
    {"errors": [{"message": "You are not authenticated.
    Please try again using valid credentials or contact
    the system administrator for more details.", "title": "Unauthorized"}]}


Account Password Update
-----------------------

Users/clients of the HTTP file transfer service can update the password
associated with their account,
assuming that this functionality is enabled for their group of accounts.

In order to update the password, the following details are required:
* account name / username
* current password
* new password

When updating a password, the new one is validated against the
active password policy.

Passwords can be updated via the web browser interface or through the JSON API.

To update their password using a web browser, clients should first login
through the HTTP file transfer service. Pages for logged users will always
present an option to change the password situated close to the logout link.

Passwords can also be updated through the JSON-based API.
A successful authentication is needed first, using the current valid password.
Afterwards, a POST request of the following format should be sent::

    curl -X POST \
        -H 'Authorization: session YOUR-SESSION-ID' \
        -H 'Content-Type: application/json' \
        -H 'Accept: application/json' \
        -d '{"current_password":"old-secret","new_password":"new-secret"}' \
        https://localhost:10443/home/__chsps__/password-update


RESTful JSON-based API
----------------------

RESTful web services allow the requesting systems to access and manipulate
textual representations of web resources by using a uniform and predefined
set of stateless operations.

The HTTP service provides a simple JSON-based API for accessing and managing
files over the HTTP protocol using a RESTful approach.

This is not a JSON-RPC API.
It is a lightweight version of the WebDAV protocol,
using JSON instead of XML.

Unlike WebDAV, there is no official standard for RESTful web APIs.
This is because REST is an architectural approach, while WebDAV is an extension
of the HTTP protocol defined in
`RFC 4918 <https://tools.ietf.org/html/rfc4918>`_.

Text in JSON-based requests and responses is always encoded using UTF-8.


Response to invalid headers or content
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For requests with invalid headers or content, the response code is
`400 Bad Request`::

    < HTTP/1.1 400 Bad Request

The body will contain a message with JSON-formatted error details::

    {
      "errors": [
            {"message": "Problems parsing JSON"}
      ]
    }


Responses to valid headers/content that cannot be processed
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For requests which have valid headers and valid content, but which cannot be
processed, the header response is::

    < HTTP/1.1 422 Unprocessable Entity

The response in JSON should be::

    {
      "errors": [
        {"message": "Text message describing the error."}
      ]
    }

..  note::
    When the URL for a folder request does not end with an `/`
    (forward slash character), the server will respond with
    a redirect towards the same URL with an appended forward slash.


GET and HEAD
^^^^^^^^^^^^

The file download request URL is structured as follows::

    https://sub.example.com:PORT/home/PATH/TO/FILE

In the above example, the URL will trigger a download request for
``/PATH/TO/FILE``.

Both `GET` and `HEAD` request methods are supported.

There is also support for the ``If-Modified-Since`` request header. The
server will reply with the standard ``304 Not Modified`` response header if
the file has not been modified since the requested date.

A file download header request would look like::

    > GET /home/PATH/TO/file HTTP/1.1

The header and content response from the server will be::

    < HTTP/1.1 200 OK
    < Server-Path: /PATH/TO/file

    FILE_CONTENT_HERE

The folder listing request URL is structured as follows::

    https://sub.example.com:PORT/home/PATH/TO/FOLDER/

In the above example, the URL will trigger a folder listing request for
``/PATH/TO/FOLDER``.

The default response content type is HTML.
To request the content as JSON, you should use::

    > GET /home/PATH/TO/FOLDER/ HTTP/1.1
    > Accept: application/json

The header response from the server will look like this::

    < HTTP/1.1 200 OK
    < Server-Path: /PATH/TO/FOLDER
    < Content-Type: application/json; charset=utf-8

The JSON formatted response shows that there are two files and two folders in
the given directory.::

    {"content": [
        {
            "name": "some-folder",
            "is_directory": true,
            "modified": 1427291663.52,
            "size": 0
            },
        {
            "name": "other-folder",
            "is_directory": true,
            "modified": 1427291076.37,
            "size": 0
            },
        {
            "name": "some-file.TXT",
            "is_directory": false,
            "modified": 1427291184.78,
            "size": 12133
            },
        {
            "name": "other.PDF",
            "is_directory": false,
            "modified": 1427291083.33,
            "size": 7073
            }
        ]
    }


..  note::
    `modified` field is in
    `POSIX/Unix time <http://en.wikipedia.org/wiki/Unix_time>`_ formatted as
    seconds with decimals representing the milliseconds.

..  note::
    If you consume this JSON in JavaScript, note that `Date()` is instantiated
    with milliseconds, so you will need to use `new Date(json_value * 1000)`.

To download as a ZIP archive an entire folder, including its sub-folders,
use the `Accept: application/zip` header in the request.

    > GET /home/PATH/TO/FOLDER/ HTTP/1.1
    > Accept: application/zip

Files inside the resulting ZIP archive are stored using their full paths.

Symbolic links are ignored when generating ZIP archives.


PUT
^^^

When using the PUT request for a file,
the file will be created if not existing
or overwritten if already existing.

Example for uploading a file named ``/reports/2018-12-10.CSV``::

    < PUT /home/reports/2018-12-10.CSV HTTP/1.1
    <
    < "SOME_CSV_HEADER", "OTHER_CSV_HEADER"
    >
    > HTTP/1.1 201 Created

When using the PUT request for a folder,
the folder will be created if not existing.
The PUT request will fail if the folder already exists
or if the parent folder does not exist.

Example for creating a new folder named ``accounting-2018-12-10``::

    < PUT /home/reports/accounting-2018-12-10/ HTTP/1.1
    > HTTP/1.1 201 Created


PUT with metadata header
^^^^^^^^^^^^^^^^^^^^^^^^

You can request uploading a file using a set of associated labels / tags /
metadata. This is done using the `metadata_fields` configuration option.

In the simplest configuration,
you define the name of an HTTP header from which to extract the
`key=value` metadata::

    [services/9ac4-1054-f0e4]
    name = HTTPS REST API
    type = https

    metadata_fields = x-labels

An HTTP header can contain multiple `key=value` metadata separated by commas.

You can also configure a list of expected metadata keys with associated
`optional` or `required` options.
In the following configuration, any REST upload request is required to contain
the `x-labels` header with a required ``tag`` metadata
while the ``project`` metadata is optional::

    [services/9ac4-1054-f0e4]
    name = HTTPS REST API
    type = https

    metadata_fields =
      x-labels, required
      tag, required
      project-*, optional

The request for uploading a file named ``/report.xml`` with associated labels
``tag=report``, ``tag=monthly``, ``project-name=ACME``, and ``project-class=A``
will be made like::

    < PUT /home/report.xml HTTP/1.1
    < X-Labels: tag=report, tag=monthly, project-name=ACME, project-class=A
    <
    < XML-CONTENT
    >
    > HTTP/1.1 201 Created

The requested HTTP header value is parsed as the following JSON structure
that is attached to data associated with the emitted events::

    {
    "tag": ["report", "monthly"],
    "project-name": ["ACME"],
    "project-class": ["A"],
    }

The the metadata is attached to the following events:

* 40017 - HTTP file uploaded with success.
* 40021 - Start uploading HTTP file.
* 40022 - HTTP file upload failed.


DELETE
^^^^^^

When using the DELETE request for a folder,
that folder will be removed recursively.

Example for deleting folder ``/reports`` together with any other folders
such as ``/reports/2017`` or ``/reports/2018``::

    < DELETE /home/reports/ HTTP/1.1
    > HTTP/1.1 204 No Content

When using the DELETE request For a file,
that file will be removed.

Example for deleting the file ``/reports/2018-12-10.CSV``::

    < DELETE /home/reports/2018-12-10.CSV HTTP/1.1
    > HTTP/1.1 204 No Content


.. _http-raw-post-upload:

POST
^^^^

POST requests support raw file uploads at a configured URL prefix and folder operations at ordinary folder URLs.

You can upload a file by sending its content as the body of a POST request to a dedicated URL.
A separate URL is required because the normal API already uses POST to accept multipart form uploads and folder commands.
The default upload URL prefix is `/__chsps__/post-upload`.
An administrator can configure this prefix using the HTTP or HTTPS service's `post_receive_url_path` option.
For example::

    [services/9ac4-1054-f0e4]
    name = HTTPS REST API
    type = https

    post_receive_url_path = /__chsps__/post-upload
    post_receive_success_text = File received.

An empty `post_receive_url_path` uses the default `/__chsps__/post-upload`.
The configured path must be absolute and cannot be `/`.

Raw POST uploads are stored directly in the authenticated user's home folder.
Append only the destination file name to the configured prefix.
For example, `/__chsps__/post-upload/report.csv` uploads to `/report.csv`.
URLs containing subfolders are rejected.

Use PUT to upload to a subfolder, such as `/home/reports/report.csv`.

When the URL is the configured prefix with or without a trailing `/`, `post_default_filename` supplies the file name.
The default template is `post-upload-{uuid}`, which generates a unique file name.
An empty configuration value also uses this template.

An explicit file name in the URL takes precedence over the default.

The default can be a fixed name or a template, such as `{account.name}-{timestamp.iso_8601_compact}.xml`.
For raw POST uploads, the resulting name must not contain path separators.

.. _http-post-filename-placeholders:

The following case-insensitive placeholders are available in `post_default_filename` for POST and AS2 uploads:

* `uuid` generates a unique identifier.
* `account.name`
* `account.peer.host`
* `account.peer.port`
* `account.peer.protocol`
* `account.uuid`

.. include:: /configuration-events/timestamp.include.rst

Send the file content directly, without multipart encoding.
The entire request body is saved unchanged regardless of its content type.

The following command uploads a local `report.csv` file using HTTP Basic authentication.
The command prompts for the account's password.

.. tab-set::

    .. tab-item:: Linux/macOS

        .. code-block:: text

            curl --user JohnD --request POST --header "Content-Type: text/csv" --data-binary @report.csv https://files.example.com/__chsps__/post-upload/report.csv

    .. tab-item:: Windows

        .. code-block:: text

            curl.exe --user JohnD --request POST --header "Content-Type: text/csv" --data-binary @report.csv https://files.example.com/__chsps__/post-upload/report.csv

A successful raw POST upload returns `200 OK`.
The response body is empty by default, or contains the UTF-8 plain text configured in `post_receive_success_text`.
The configuration example above returns `File received.`.


AS2 upgrades in version 6.3.0
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Existing HTTP and HTTPS service configurations are migrated automatically:

* `as2_default_filename` is renamed to `post_default_filename`, shared by AS2 and raw POST uploads.
* `as2_no_mdn_success_text` is renamed to `post_receive_success_text`.

If both the old and new option names are present, the new value takes precedence, including an explicitly empty value.
An empty `post_default_filename` uses `post-upload-{uuid}`.
AS2 uploads without a supplied file name therefore use this UUID-based name instead of the previous `as2-received-file.TIMESTAMP` fallback.

The migrated success text applies only to raw POST uploads.
AS2 uploads without a requested MDN return an empty response body, even when `post_receive_success_text` is configured.
Clients that previously checked the AS2 success text must use the HTTP status instead.

AS2 requests require `Message-ID`, `AS2-From`, and `AS2-To` headers, even when a default file name is configured.
Use the dedicated raw POST endpoint for uploads without AS2 headers.


Folder operations
~~~~~~~~~~~~~~~~~

You can execute folder operations by sending a POST request with an
`application/json; charset=utf-8` content type for a folder path.

Below is the list of supported commands:

* delete
* create-folder
* create-folder-if-missing

If all commands are successful, the response will be::

    < HTTP/1.1 200 OK

If the request is not well formatted, the response will be `400` and no
action will be performed::

    < HTTP/1.1 400 Bad Request
    < Content-type: application-json; charset=utf-8
    <
    < {
    <   "errors": [
    <     {"message": "Details about what is not right."}
    <   ]
    < }

When at least one command fails, the response will contain a result combining
the results of all commands.
For successful commands, the `message` is `null`.
Besides the error message, each error will contain the associated `target`::

    < HTTP/1.1 422 Unprocessable Entity
    < Content-type: application-json; charset=utf-8
    <
    < {
    < "errors": [
    <     {"target": "child-file", "message": null},
    <     {"target": "child-folder", "message": "Invalid name 'child-folder'."},
    <     {"target": "other-file", "message": null},
    <     ]
    < }


Deleting / removing folders
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The following example will delete ``/home/path/to/folder/child-file``.

The request will look like::

    > POST /home/path/to/folder
    > Content-type: application-json; charset=utf-8
    >
    > {
    > "commands": [
    >     {
    >         "command": "delete",
    >         "target": "child-file"
    >         }
    >     ]
    > }

You can recursively remove folders.
The following example will delete a folder located at
``/home/path/to/folder/child-folder`` together with all its member contents
and child files/folders.

The request will look like::

    > POST /home/path/to/folder/
    > Content-type: application-json; charset=utf-8
    >
    > {
    > "commands": [
    >     {
    >         "command": "delete",
    >         "target": "child-folder"
    >         }
    >     ]
    > }


Creating new folders
~~~~~~~~~~~~~~~~~~~~

The following example will create a new folder
``/home/path/to/folder/new-folder-name``.

The request will look like::

    > POST /home/path/to/folder/
    > Content-type: application-json; charset=utf-8
    >
    > {
    > "commands": [
    >     {
    >         "command": "create-folder",
    >         "target": "new-folder-name"
    >         }
    >     ]
    > }


Creating a folder if missing
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The following example will create a new folder at
``/home/path/to/folder/new-folder-name`` and will not raise an error if
the folder already exists.

The request will look like::

    > POST /home/path/to/folder/
    > Content-type: application-json; charset=utf-8
    >
    > {
    > "commands": [
    >     {
    >         "command": "create-folder-if-missing",
    >         "target": "new-folder-name"
    >         }
    >     ]
    > }


Triggering custom actions for members of a folder
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The following example will perform the `approve` custom trigger on
``/home/path/to/folder/some-file.txt`` and
``/home/path/to/folder/another-file.pdf``.

The request will look like::

    > POST /home/path/to/folder
    > Content-type: application-json; charset=utf-8
    >
    > {
    > "commands": [
    >     {
    >         "command": "YOUR-CUSTOM-TRIGGER-NAME",
    >         "target": ["some-file.txt", "another-file.pdf"]
    >         }
    >     ]
    > }


Combining requests
^^^^^^^^^^^^^^^^^^

You can combine multiple commands into a single request.

The request will look like::

    > POST /home/path/to/folder/
    > Content-type: application-json; charset=utf-8
    >
    > {
    > "commands": [
    >     {
    >         "command": "delete",
    >         "target": "child-file"
    >         },
    >     {
    >         "command": "create-folder",
    >         "target": "sibling-folder"
    >         },
    >     {
    >         "command": "YOUR-CUSTOM-TRIGGER-NAME",
    >         "target": ["some-file.txt", "another-file.pdf"]
    >         },
    >     {
    >         "command": "delete",
    >         "target": "other-file"
    >         }
    >     ]
    > }

..  note::
    Command names are case-sensitive.
    The command target is also case-sensitive, with the exception of files
    and folders stored on NTFS or other case-insensitive file systems.


HTTP WebDAV API
---------------

SFTPPlus HTTP service implements DAV Compliance Class 1 of the WebDAV HTTP extension,
as defined in `RFC 4918 <https://tools.ietf.org/html/rfc4918>`_.

We are working to fully implement the WebDAV extensions as documented in the
RFC.

In this section, we document what is currently implemented server-side.
Anything that is not documented here can be considered as not yet implemented.
Get in contact with us if you want a WebDAV feature which is not yet
implemented.

A WebDAV client-side implementation is available in SFTPPlus as :doc:`a WebDAV location </configuration-client/webdav>`

In the context of the SFTPPlus server-side implementation,
the WebDAV collection resources are folders/directories
while non-collection resources are files.

..  note::
    Windows File Explorer and Windows Mapped Drives are not supported.
    The WebDAV protocol was supported in Windows using the WebClient service.
    The `WebClient is no longer present <https://help.nextcloud.com/t/end-of-microsoft-support-for-its-webclient-service-on-windows-10-and-11/174121>`_
    in recent Windows versions.
    Also, for older versions of Windows, the WebClient service was only supporting `non-authenticated WebDAV servers <https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/credentials-prompt-access-webdav-fqdn-sites>`_.


PROPFIND
^^^^^^^^

The returned properties are using the `http://apache.org/dav/props/` namespace:

* `displayname` - name of the file or folder.
* `getcontentlength` - size of the file in bytes.
  This property is omitted for folders (collections), as per RFC 4918.
* `getlastmodified` - last modified date of the file or folder.
* `resourcetype` - present if the resource is a folder. Contains the child element `collection`.
* `iscollection` - present if the resource is a folder / directory.

The `Depth` request header is supported with values of `0` and `1`,
with the optional `noroot` value.

`infinity` depth is not supported and will be handled as depth `1`.


PROPPATCH
^^^^^^^^^

SFTPPlus does not allow modifying the properties of files or folders.
Any PROPPATCH request will respond with `403 Forbidden`.


MKCOL
^^^^^

When requested for a path which does not exist, it will create a new folder.

It will fail if the folder already exists or
if there is already a file with the same name, as requested by the WebDAV specification.

It is not supported for file URLs.


GET and HEAD
^^^^^^^^^^^^

When requested for a file, it will return the content of the file.
It will behave similarly to the REST API.

HEAD has the same behaviour and will return the same response codes as for GET,
with the exception that the body is always empty.


DELETE
^^^^^^

As defined by the WebDAV specification, DELETE will remove/delete a file.
When requested for a folder, it will do a recursive delete for that folder.


PUT
^^^

In SFTPPlus, a PUT request in the context of WebDAV has the same behaviour as
the REST API.

The specification does not define the behaviour of the PUT method for
existing or non-existing folders.
In SFTPPlus it will behave like the REST API.

To create a folder, make sure the URL ends with a trailing forward slash (`/`).
Otherwise, a PUT request will be considered as a file upload request.


COPY
^^^^

The `COPY` method is supported only for files (non-collection resources).

The `Overwrite: F` header is supported.
If the destination file already exists and the `Overwrite: F` header is set,
the server will respond with a `412 Precondition Failed` response code.

Response `400` is returned if the request does not contain the `Destination` header.

The following response codes are returned:

* 201 (Created) - The source resource was successfully copied.
  The COPY operation resulted in the creation of a new resource.
* 204 (No Content) - The source resource was successfully copied to a preexisting destination resource.
* 403 (Forbidden) - The operation is forbidden.
  A special case for COPY could be that the source and destination resources are the same resource.
* 412 (Precondition Failed) - A precondition header check failed,
  e.g., the Overwrite header is "F" and the destination URL is already mapped to a resource.

`COPY` for Collections/folders is not yet supported.


MOVE
^^^^

The `MOVE` method is supported for files and directories

* 201 (Created) - The source resource was successfully moved.
  The MOVE operation resulted in the creation of a new resource.
* 204 (No Content) - The source resource was successfully moved to a preexisting destination resource.
* 403 (Forbidden) - The operation is forbidden.
  A special case for MOVE could be that the source and destination resources are the same resource.
* 412 (Precondition Failed) - A precondition header check failed,
  e.g., the Overwrite header is "F" and the destination URL is already mapped to a resource.


Browser HTML API
----------------

The HTTP service provides a browser-friendly API for managing files using HTML.
The API is designed to be integrated with HTML FORM elements.

It is based on the GET, HEAD and POST HTTP methods.


GET and HEAD
^^^^^^^^^^^^

A GET request for a file will return the file content, while for a folder
it will return an HTML markup describing the members of that folder.

The following response codes are returned:

* 200 - when the request was successful
* 404 - when the request path doesn't exist
* 403 - when permission is denied
* 400 - on any other error

The HEAD request will return no content, and will have the same response code
as for GET.


POST
^^^^

The data for POST requests is encoded using multipart/form-data.

Here is an example of HTML code which can be used to upload a file,
create a new folder and select which files or folders to delete.::

    <form
      action=""
      method="POST"
      enctype="multipart/form-data"
      >
      <input
        name="upload-file"
        type="file"
        multiple="true"
        />
      <button
        type="submit"
        name="action"
        value="upload-file"
        >Upload files</button>

      <button
        type="submit"
        name="action"
        value="YOUR-CUSTOM-TRIGGER-NAME"
        >Custom trigger action</button>

      <input
        name="new-folder"
        type="text"
        />
      <button
        type="submit"
        name="action"
        value="create-folder"
        >Create new folder</button>

      <input
        type="checkbox"
        name="selected-members"
        value="Reports-2019-12-13"
        ></input>
      <input
        type="checkbox"
        name="selected-members"
        value="file-2.PDF"
        ></input>
      <input
        type="checkbox"
        name="selected-members"
        value="file-3.TXT"
        ></input>
      <input
        type="checkbox"
        name="selected-members"
        value="file-2.PDF"
        ></input>
      <button
        type="submit"
        name="action"
        value="delete-members"
        >Delete selected items</button>

Looking at the low level HTTP API,
the request to create a new folder with name `new-folder` is::

    > POST /home/path/to/folder/ HTTP/1.1
    > Content-type: multipart/form-data; boundary=----Browser4sDB61mTyhxl1VS9

    ------Browser4sDB61mTyhxl1VS9
    Content-Disposition: form-data; name="action"

    create-folder
    ------Browser4sDB61mTyhxl1VS9
    Content-Disposition: form-data; name="new-folder"

    test-folder
    ------Browser4sDB61mTyhxl1VS9--

To delete multiple members of the folder, the request would be::

    > POST /home/path/to/folder/ HTTP/1.1
    > Content-type: multipart/form-data; boundary=----BrowserDpxASFZnpR6imXgG


    ------BrowserDpxASFZnpR6imXgG
    Content-Disposition: form-data; name="action"

    delete-members
    ------BrowserDpxASFZnpR6imXgG
    Content-Disposition: form-data; name="selected-members"

    tmp0gdd8j.txt
    ------BrowserDpxASFZnpR6imXgG
    Content-Disposition: form-data; name="selected-members"

    tmp0t2rw4.pdf
    ------BrowserDpxASFZnpR6imXgG
    Content-Disposition: form-data; name="selected-members"

    tmp0t6kdr.csv
    ------BrowserDpxASFZnpR6imXgG--

To perform a custom trigger action on multiple members of the folder, the
request would look as follows.
(replace `YOUR-CUSTOM-TRIGGER-NAME` with the name of your trigger)::

    > POST /home/path/to/folder/ HTTP/1.1
    > Content-type: multipart/form-data; boundary=----BrowserDpxASFZnpR6imXgG


    ------BrowserDpxASFZnpR6imXgG
    Content-Disposition: form-data; name="action"

    YOUR-CUSTOM-TRIGGER-NAME
    ------BrowserDpxASFZnpR6imXgG
    Content-Disposition: form-data; name="selected-members"

    some-file.txt
    ------BrowserDpxASFZnpR6imXgG
    Content-Disposition: form-data; name="selected-members"

    another-actioned-file.pdf
    ------BrowserDpxASFZnpR6imXgG--


action
~~~~~~

Name of the requested action.

:type: string
:available values:
    * create-folder
    * upload-file
    * delete-members
    * download-members
    * CUSTOM-TRIGGER-NAME


new-folder
~~~~~~~~~~

Name of the folder requested to be created.

:type: string


upload-file
~~~~~~~~~~~

Content of the file requested for upload.

:type: file


selected-members[]
~~~~~~~~~~~~~~~~~~

List of member names requested for removal or bulk download.

:type: list


Checking a browser session
--------------------------

Send `GET /__chsps__/login` with `Accept: application/json` and the session cookie to check an existing login.
This works for username and password authentication, OpenID Connect authentication, and public sessions.
The `is_public` field identifies public sessions.
A valid session returns HTTP 200 with `Content-Type: application/json`::

    {"username": "alice", "can_change_password": true, "is_public": false}

A missing, expired, or uninitialized session returns HTTP 401 with `Content-Type: application/problem+json`::

    {
        "type": "about:blank",
        "title": "Unauthorized",
        "status": 401,
        "detail": "An existing cookie session is required."
    }

This request neither creates a session nor extends its inactivity timeout.
Authorization headers alone do not authenticate this endpoint.
Responses must not be cached.
Directory listing responses contain `content`; retrieve the account name from the session endpoint.
The Gen3 Web Client validates the session when the file browser opens.
After successful validation, it checks the session every 10 seconds while the file browser remains open.
An expired session returns the user to the login page.
After signing in again, the user returns to the same path.
