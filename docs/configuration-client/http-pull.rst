HTTP(S) file download
=====================

This page lists the configuration options for an `http-pull` source location.
For examples, use cases, and operational guidance,
see :doc:`HTTP(S) file download operations </operation-client/http-pull>`.


.. include:: /configuration-client/locations-commons.include.rst


url
---

:Default value: Empty
:Optional: No
:Values: * text
:From version: 4.23.0
:Description:
    Full URL of the remote resource to download.
    TLS options apply only to `https://` URLs.
    See :ref:`http-pull-requests`.


authentication_method
---------------------

:Default value: `basic-authentication-scheme`
:Optional: Yes
:From version: 6.3.0
:Values: * `basic-authentication-scheme`
         * `header`
:Description:
    Authenticate using HTTP Basic credentials or a header containing a protected secret.
    See :ref:`http-pull-authentication`.


username
--------

:Default value: Empty
:Optional: Yes
:From version: 4.23.0
:Values: * Text.
:Description:
    Username for HTTP Basic authentication, or the header name for header authentication.
    An empty username is valid only with `authentication_method = basic-authentication-scheme`.
    Select that method and leave the username empty when the server does not require authentication.
    See :ref:`http-pull-authentication`.


password
--------

:Default value: Empty
:Optional: Yes
:From version: 4.23.0
:Values: * Plain text password.
         * Empty.
:Description:
    Password for HTTP Basic authentication, or the header value for header authentication.
    See :ref:`http-pull-authentication`.


request_method
--------------

:Default value: `GET`
:Optional: Yes
:Values: * `GET`
         * `POST`
         * `PUT`
:From version: 4.23.0
:Description:
    HTTP method for the download request.
    Values are case-insensitive; an empty value uses `GET`.
    See :ref:`http-pull-requests`.


probe_path
----------

:Default value: Empty
:Optional: Yes
:Values: * URL-encoded path beginning with a single `/`, with an optional query string.
:From version: 6.2.0
:Description:
    Path and optional query string for the authentication request.
    Leave empty to use the complete `url`.
    Full URLs, paths beginning with `//`, fragments, backslashes, and unencoded whitespace are not supported.
    See :ref:`http-pull-authentication`.


probe_method
------------

:Default value: `HEAD`
:Optional: Yes
:Values: * `HEAD`
         * `GET`
         * `POST`
:From version: 6.2.0
:Description:
    HTTP method for the authentication request.
    An empty value uses `HEAD`.
    See :ref:`http-pull-authentication`.


request_body
------------

:Default value: `Empty`
:Optional: Yes
:Values: * Any text
         * `seed-file`
:From version: 4.23.0
:Description:
    Fixed request body, or `seed-file` to use a local file as the body.
    Leave empty for an empty request body; `GET` requires an empty value.
    See :ref:`http-pull-request-bodies`.


request_headers
---------------

:Default value: `Empty`
:Optional: Yes
:Values: * `HEADER_NAME: HEADER VALUE`
         * Multiple headers, one header per line.
:From version: 4.23.0
:Description:
    Additional headers for both authentication and download requests.
    Use one `NAME: VALUE` pair per line, or leave empty for no additional headers.
    See :ref:`http-pull-request-headers`.


response_code
-------------

:Default value: `2**`
:Optional: Yes
:Values: * text
         * matching expression
:From version: 4.23.0
:Description:
    Matching expression for successful authentication and download response codes.
    An empty value accepts any response code.
    See :ref:`http-pull-response-codes`.


transfer_mode
-------------

:Default value: `streaming`
:Optional: Yes
:Values: * `streaming`
         * `store-and-forward`
:From version: 6.3.0
:Description:
    How to make HTTP responses available to transfers: stream them directly or store them locally first.
    See :ref:`http-pull-transfer-modes`.


response_file_name
------------------

:Default value: `http-pull.file`
:Optional: Yes
:Values: * Fixed text.
         * File name template.
:From version: 4.23.0
:Description:
    Fixed name or template for the response file, without directory separators.
    Templates support `{uuid}`, `{size}`, and `{now.*}` placeholders.
    See :ref:`http-pull-response-names`.


response_overwrite_rule
-----------------------

:Default value: `fail`
:Optional: Yes
:Values: * `fail`
         * `skip`
         * `overwrite`
         * `timestamp-existing`
         * `timestamp-new`
:From version: 6.3.0
:Description:
    Policy for an existing stored response with the same name as a new response.
    Applies only to `store-and-forward` mode.
    See :ref:`http-pull-existing-responses`.


.. include:: /configuration/ssl-client.include.rst
.. include:: /configuration/ssl.include.rst
