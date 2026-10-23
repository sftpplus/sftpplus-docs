HTTP / HTTPS / AS2
==================

The `http` / `https` service allows the same level of file access as the
other available file transfer services, such as FTPS or SFTP.

..  contents:: :local:


Introduction
------------

When configured for a ``some.example.com`` address and the ``18080`` port, the
service will be available at the URL ``http://some.example.com:18080``, and it
will redirect users to the start URL ``http://some.example.com:18080/home/``.

As this page focuses on configuration options, please refer to the dedicated
:doc:`HTTP/HTTPS operations</operation/http>` page.


Below you can find the list of available configuration options.

.. include:: /configuration-server/service-commons.include.rst


languages
---------

:Default value: `en`
:Optional: Yes
:Values: * Language ISO code
:From version: 4.14.0
:Description:
    This configures the language for the web file transfer
    client user interface.

    The available languages are:
    * `en` - English
    * `de` - German
    * `es` - Castellano / Spanish
    * `fr` - French
    * `ro` - Romanian
    * `vi` - Vietnamese
    * `zh_cn` - Chinese (Simplified)
    * `zh_tw` - Chinese (Traditional)
    * `zh_hk` - Chinese (Hong Kong)


    When left empty, the Gen 3 Web Client offers all supported languages.
    It uses the browser's saved language preference when available, or English otherwise.
    The Gen 1 and Gen 2 Web Clients default to English when this option is empty.

    When a single language is configured, the Gen 3 Web Client uses that language and hides the language selector, regardless of the browser's saved preference.


ui_version
----------

:Default value: ui-gen-2 (Since 5.0.0)
:Optional: Yes
:Values: * ui-gen-1
         * ui-gen-2
         * ui-gen-3
:From version: 4.16.0
:Description:
    This defines the UI variant used for the Web Client.

    The latest version is `ui-gen-3`.

    To use the legacy UI found in SFTPPlus version 4.15.0 or older, set this
    to `ui-gen-1`.


allow_password_recovery
-----------------------

:Default value: `No`
:Optional: Yes
:Values: * `Yes`
         * `No`
:From version: 6.1.0
:Description:
    Allow users to recover a forgotten password by email.

    See :doc:`/configuration-auth/password-update` for the requirements and configuration steps.


base_url
--------

:Default value: Empty
:Optional: Yes
:Values: * Absolute HTTP or HTTPS URL
:From version: 6.1.0
:Description:
    Public base address used to generate links for this HTTP or HTTPS service,
    including password recovery links.

    See :ref:`http-public-url` for setup requirements and instructions for testing the address.


login_footnotes
---------------

:Default value: Empty
:Optional: Yes
:Values: * Text
:From version: 5.1.0
:Description:
    This configuration can be used to define a custom footnote with additional information on the login page.

    ..  note::
        This functionality is not available when using Internet Explorer 11.

    ..  note::
        This configuration is only available for `ui_version = ui-gen-2` or newer.

    It is implemented as a link that reveals the additional information when accessed.

    The configuration is defined as the following elements, on separate lines::

        LINK_TEXT_FIRST_LINE
        TITLE_TEXT_SECOND_LINE
        The content of the message box
        is in these remaining lines.

        The content can be defined on multiple lines with distinct paragraphs.

    The text of the footnote link is defined by the first line.
    The second line is the title of the message box to be opened.
    The remaining lines are the content of the message box.

    Leave this configuration empty to hide the footnote link on the login page.


theme_path
----------

:Default value: Empty
:Optional: Yes
:Values: * Absolute path on the local filesystem.
:From version: 3.42.0
:Description:
    Absolute path to a local directory containing the files required to
    customize the HTTP transfer service.

    The folder needs to contain at least the 'main.css' and `main.js` files.

    Leave it empty when you don't want to customize the appearance of the
    HTTP file transfer service.

    You can find more information on the usage of a theme path on the
    :doc:`HTTP/HTTPS operations</operation/http>` page.

    ..  attention::
        The custom appearance functionality is released as a `feature preview`.
        We encourage you to try this functionality and send feedback.
        The HTML and CSS markup might be changed in future releases.


public_error
------------

:Default value: `No`
:Optional: Yes
:From version: 4.27.0
:Values: * `Yes`
         * `No`
:Description:
    When set to `Yes` it will advertise to the end users the reason why
    the authentication failed.

    When set to `No`, end users will receive a generic authentication
    failure message.

    ..  warning::
        Exposing the error details can weaken the security of your server.
        For example, when receiving a detailed error "Invalid password",
        an attacker will know that the username is valid and in this way
        discover the name of valid usernames.


public_account_uuid
-------------------

:Default value: Empty
:Optional: Yes
:Values: * UUID to application account.
         * Empty.
:From version: 3.40.0
:Description:
    This configuration option can be used to make a set of files available
    over HTTP/HTTPS without requiring an username or password.

    The files for this account will be available under the `/public/` URL
    or another suffix of your choosing, as configured for `public_name`.

    Leave it empty to not allow public access.
    Trying to access the '/public/' URL will result in
    `404 Page Not Found` error.

    Credentials will still be required when accessing the '/home/' URL,
    which is dedicated to the private/protected access.

    Using a dedicated application account to configure public access allows
    you to set fine grained access to the public files.
    The public files are not limited to read-only access.

    Only application accounts defined in the main configuration are
    supported.
    OS accounts or external application accounts are not supported.


public_name
-----------

:Default value: `public`
:Optional: Yes
:Values: * Name of the URL fragment.
         * `ROOT`
:From version: 4.3.0
:Description:
    This defines the URL name under which the public files are available.

    For example, when `public_name = public-access`, public files are
    available under an URL ending with `/public-access`, such as
    `https://www.domain.com/public-access`.

    Set it to `ROOT` to have nothing special appended to the URL
    corresponding to the root of the HTTP/HTTPS file transfer service.

    When this is empty, the default value of `public` is used.

    This configuration is ignored when `public_account_uuid` is not defined.


as2_receive_name
----------------

:Default value: `as2receive`
:Optional: Yes
:Values: * Name of the URL fragment for AS2 receive requests.
         * /path-name
         * /parent/path-name (Since version 4.26.0)
:From version: 4.5.0
:Description:
    This defines the URL path used to receive AS2 requests.

    For example, when `as2_receive_name = as2receive`,
    AS2 files will be accepted on the URL `https://www.domain.com/as2receive`.

    It can also be configured using a sub-path.
    For example, when `as2_receive_name = /as2/receive.in`,
    AS2 files will be accepted on the URL `https://www.domain.com/as2/receive.in`.


as2_receive_path
----------------

:Default value: Empty
:Optional: Yes
:Values: * Path to a directory in the user's home folder.
         * Empty
:From version: 4.5.0
:Description:
    This defines the path used to store the files received via AS2 for each
    user.

    This is a path relative to the home path of each user.

    For example, when `as2_receive_path = /as2/receive`,
    and an account has `home_folder_path = C:/Users/JohnD`,
    files received through AS2 are stored in `C:/Users/JohnD/as2/receive`.

    Leave it empty to store the files in the account's root home directory.


as2_pending_path
----------------

:Default value: `_as2_pending`
:Optional: Yes
:Values: * Path to a directory in the user's home folder.
         * Empty
:From version: 4.28.0
:Description:
    This defines the path inside each user's home folder,
    used to temporarily store the files received via AS2 before they are validated.

    This is a path relative to the home path of each user.

    For example, when `as2_pending_path = /as2/pending`,
    and an account has `home_folder_path = C:/Users/JohnD`,
    pending files are stored in `C:/Users/JohnD/as2/pending`.

    ..  note::
        The path configured at `as2_pending_path` should be on the same filesystem as the path configured at `as2_receive_path`.
        This is because the files are moved from the temporary pending folder to the final folder using an internal filesystem rename operation,
        and moving across filesystems does not atomically create the destination with the full content.


as2_default_filename
--------------------

:Default value: Empty
:Optional: Yes
:Values: * Fixed name for a file
         * Template for filename.
:From version: 4.14.0
:Description:
    This defines the file name used to store the received AS2 data when
    there are no AS2 request headers for the file name.

    When this configuration is empty, and the AS2 request doesn't include a
    filename, the data is stored using a file named
    `as2-received-file.TIMESTAMP`.

    This can also be configured as a file name template.
    For example, with the following configuration the actual file name created
    to store the received data will look like `john_d-20210902T174910.xml`,
    where `john_d` is the name of the account uploading the file::

        as2_default_filename = {account.name}-{timestamp.iso_8601_compact}.xml

    Check the :doc:`AS2 server operation</operation/as2-server>` page for more information on the available placeholders.


as2_receive_private_certificate
-------------------------------

:Default value: Empty
:Optional: Yes
:From version: 5.21.0
:Values: * UUID of a *private-certificate* vault item
         * Empty
:Description:
    This defines the private key and certificate used to decrypt the files received via AS2 and sign the message disposition notification (MDN) response.

    Leave it empty to use the general private certificate.


as2_no_mdn_success_text
-----------------------

:Default value: Empty
:Optional: Yes
:Values: * Any text
:From version: 4.17.0
:Description:
    This defines the response sent by SFTPPlus AS2 server
    when a message was successfully received but the client has not requested
    a MDN response.

    Leave it empty to not return any explicit message.
    SFTPPlus will use the standard HTTP `201 Created` status to let the client
    know that the file was successfully created on the server.


triggers
--------

:Default value: Empty
:Optional: Yes
:Values: * Comma-separated values.
         * Action name, Button Colour, Optional Group UUID
:From version: 3.54.0
:Description:
    This configuration allows defining one or more custom buttons for the
    client web interface.

    You can define multiple trigger buttons, one definition per line.

    The first value is the name of the trigger and the text shown on the
    button.
    The second value is the type of the button and is defined as a button
    colour.

    The third value is optional and defines the group of users for which
    the trigger is available.
    When not defined, the trigger is available to all groups.

    Leave it empty to not show any additional buttons in the client web
    interface.

    You can find more information on the usage of trigger buttons on the
    :doc:`HTTP/HTTPS operations</operation/http>` page.


metadata_fields
---------------

:Default value: Empty
:Optional: Yes
:Values: * Empty
         * Name of HTTP header.
         * key name matching expression, list of options
:From version: 4.15.0
:Description:
    This is used to configure the expected metadata header used making an
    HTTP API requests.

    This is configured as a multi-line option.

    The first line contains the name of the header used to extract the
    associated metadata and an optional list of header options.

    The following lines contain comma separated definitions for the expected
    key/value metadata.

    The first value on each line is the name of the metadata key
    or a matching expression for the metadata key.

    The other values from the line are one of the following options:

    * optional - request is processed even if metadata is missing
    * required - request fails if metadata is not provided in the request

    Leave it empty to not process any metadata for file operations.

    When the metadata header name is configured without any key/value
    specification the request will accept any provided metadata and will
    handle them as optional.

    The requested HTTP header value should be a
    `key=value` `comma separated values (CSV)
    <https://datatracker.ietf.org/doc/html/rfc4180>`_ list.
    For example the following HTTP header::

        X-Metadata: tag=report, tag=monthly, project-owner=John Doe

    is parsed as the following JSON structure::

        {
        "tag": ["report", "monthly"],
        "project-owner": ["John Doe"]
        }

    The simplest configuration in which any value from the `x-sftpplus`
    header is accessible is::

        metadata_fields = x-sftpplus

    A more complex configuration example in which:

    * the `x-metadata` header is required and expected to have
      the `tag` key/value fields, and
    * keys starting with `project-` are accepted but optional.

    The request will succeed if the `x-metadata` header is not provided,
    as by default the processing of the header is optional::

        metadata_fields =
          x-metadata
          tag, required
          project-*, optional

    If you require a set of predefined keys but also accept any arbitrary
    keys, you can configure it as below.
    This will fail if the `x-metadata` HTTP header is not provided.
    This will fail if the `tag` metadata is not provided in the header's value
    and will accept any other extra metadata::

        metadata_fields =
          x-metadata, required,
          tag, required
          *, optional

    You can find more information on API requests with a metadata header on the
    :doc:`HTTP REST API</developer/http-api>` page.


announce_session_authentication
-------------------------------

:Default value: `yes`
:Optional: Yes
:Values: * `yes`
         * `no`
:From version: 3.40.0
:Description:
    When set to `no` the session authentication is still available, but it
    will not be advertised as part of the `www-authenticate` header.


..  note::
    SSL-specific options are only available for the `https` service type.

..  warning::
    When the `tls_mutual_certification_authorities` configuration option is enabled,
    web browsers should include an SSL certificate signed by the same certificate authority.


api_backend_uuid
----------------

:Default value: Empty
:Optional: Yes
:Values: * Empty
         * UUID of an HTTP event handler
:From version: 5.16.0
:Description:
    This is configured with an UUID of an event handler.
    When a file is successfully uploaded,
    SFTPPlus will trigger this event handler.
    It will wait for the response from the HTTP event handler before sending back the response to the HTTP client that requested the file upload.

    Together with the `api_passthrough_headers` configuration option,
    the HTTP event handler can be used to return dynamic HTTP headers in the response for a file upload.

    The HTTP file upload process will block until the HTTP event handler returns with a response.

    The HTTP event handler needs to be setup with the following filters::

        [event-handlers/6a485d56-7140-11f0-91e0-6b3abd6aa2c9]
        target: 40017
        data_filter: api_backend, yes

    This will ensure that the event handler is only active for the HTTP service API requests, which is a blocking / synchronous request.
    Otherwise, the event handler will be triggered for the default non-blocking / asynchronous requests.

    Leave it empty to not use a blocking HTTP event handler.


api_passthrough_headers
-----------------------

:Default value: Empty
:Optional: Yes
:Values: * Lower-case name of HTTP header
         * Comma-separated names for HTTP headers
:From version: 5.16.0
:Description:
    This configuration option can be used to define which headers are forwarded from the API backend to the HTTP client that has requested a file upload.

    For example, when a file is uploaded, SFTPPlus will connect to the API backend,
    using the HTTP event handler,
    and will forward to the HTTP client the value for the ``filename`` and ``order_id`` headers,
    as returned by the API backend::

        [services/9ac4-1054-f0e4]
        name = HTTPS File Transfer Service
        type = https
        api_passthrough_headers = filename, order_id


api_partial_success_headers
---------------------------

:Default value: Empty
:Optional: Yes
:Values: * Single header with a name and at least one value.
         * Multiple headers, each header on a separate line.
:From version: 5.16.0
:Description:
    This configuration option can be used to define which headers sent to the HTTP client,
    when no valid response was obtained from the API backend.

    Each line should start with the header name, followed by `:`.
    Each line should end with the header's values.

    For example::

        [services/9ac4-1054-f0e4]
        name = HTTPS File Transfer Service
        type = https
        api_partial_success_headers = error: No response from API backend

    You can configure multiple headers by defining each header on a separate
    line::

        [services/5300-19d0-92ce]
        type = http
        api_partial_success_headers =
          filename: Unknown
          error: No response from API backend

    ..  note::
        Header names are case insensitive and will always be sent in lowercase.
        Multiple headers with the same name are not supported.


.. include:: /configuration-server/service-http.include.rst
