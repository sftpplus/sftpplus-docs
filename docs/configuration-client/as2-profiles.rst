AS2 Profiles
============

Introduction
------------

Profiles describe local AS2 identities and remote trading partners.
They are stored in dedicated `[profiles/UUID]` sections and are separate from user accounts.

An :doc:`AS2 location <as2>` selects one local profile and one partner profile for sending files.
Locations define outgoing encryption, signatures, compression, and MDN handling.

SFTPPlus transfers handle the actual movement of files over AS2.
They define which files to send, when to send them, and which AS2 location to use as the destination.
The selected location supplies the message processing rules and references the local and trading partner profiles.

A partner profile can reference an associated AS2 location and transfer for sending from the local filesystem.
The Web Manager manages their common sending options from the partner profile.
The location and transfer remain regular configuration sections,
so advanced options remain available through their own configuration pages.

An :doc:`HTTP or HTTPS service </configuration-server/http-service>` accepts incoming AS2 requests.
The HTTP or HTTPS service selects the local AS2 profile whose URL name and private certificate are used for receiving.
Every enabled partner profile is available through every AS2-enabled HTTP or HTTPS service.
The `AS2-From` header selects a partner by its `as2_identifier`.

Partner profiles define incoming HTTP credentials, AS2 signature validation, asynchronous MDN HTTPS trust, and the absolute path for received files.
AS2 receiving uses the service's authentication list, falling back to the server's list when none is configured.
This list must include an active application authentication method, even for partners configured to allow anonymous receiving.
Only application authentication methods accept AS2 credentials; other method types are skipped.
Application authentication resolves these credentials against partner profiles instead of file transfer accounts.
Partners inherit the default group's file permissions, source IP rules, file limits, virtual folders, and home folder creation settings.
Settings from a former account or its other groups do not apply.
Use the default group and the HTTP or HTTPS service's connection and security settings to restrict access.


name
----

:Default value: Empty
:Optional: No
:From version: 6.3.0
:Values: Text
:Description:
    A name to identify this AS2 profile in the configuration and Web Manager.


description
-----------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: Text
:Description:
    An administrator note describing the purpose of this AS2 profile.


type
----

:Default value: None
:Optional: No
:From version: 6.3.0
:Values: * `as2-local`
         * `as2-partner`
:Description:
    Selects the profile's configuration type.
    Use `as2-local` for the local identity when sending or receiving AS2 files, and `as2-partner` for the remote trading partner.


enabled
-------

:Default value: Yes
:Optional: Yes
:From version: 6.3.0
:Values: * Yes
         * No
:Description:
    Enables the profile for use by AS2 locations and incoming HTTP or HTTPS services.
    If either selected profile is disabled, the AS2 location fails to start,
    and transfers using that location fail to send files.
    A disabled local or partner profile cannot be used to receive AS2 files.


associated_location
-------------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: UUID of an `as2` location, or empty
:Description:
    Available for `as2-partner` profiles.
    Selects the location whose message settings are managed through this partner profile.
    The location must reference this profile through `as2_remote_profile`.
    The Web Manager prevents changing the partner on a location associated with a partner.

    During the upgrade to version 6.3, when this option is absent,
    the first AS2 location referencing the partner is selected automatically and the association is saved.
    Matching locations are considered in configuration section order.
    An explicitly empty value disables automatic selection.


associated_transfer
-------------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: UUID of a transfer, or empty
:Description:
    Available for `as2-partner` profiles.
    Selects the transfer whose source, monitoring, and archiving options are managed through this partner profile.
    Its source must be a local filesystem location and its destination must be `associated_location`.
    The Web Manager restricts the source to local filesystem locations
    and prevents changing this transfer's destination location.

    During the upgrade to version 6.3, when this option is absent,
    the first transfer targeting the associated location is selected automatically and the association is saved.
    Matching transfers are considered in configuration section order.
    An explicitly empty value disables automatic selection.
    Invalid association references are reported in the partner profile's configuration error.
    Selecting or clearing an association does not create, delete, start, or stop its underlying component.
    Other locations and transfers can continue to use the same partner profile.


as2_identifier
--------------

:Default value: Empty
:Optional: No
:From version: 6.3.0
:Values: Text
:Description:
    The protocol identifier agreed with the trading partner.
    When sending, the local profile supplies `AS2-From` and the partner profile supplies `AS2-To`.
    When receiving, `AS2-From` must match an enabled partner profile's identifier.
    Incoming HTTP credentials are independent of this identifier.


as2_receive_name
----------------

:Default value: `as2receive`
:Optional: Yes
:From version: 6.3.0
:Values: URL path, or empty for `/as2receive`
:Description:
    Available for `as2-local` profiles.
    Defines the URL path where an HTTP or HTTPS service accepts incoming AS2 messages for this local identity.
    For example, `as2_receive_name = as2receive` accepts messages at `/as2receive`.
    A nested path such as `/as2/receive` is also supported.
    When the option is absent or empty, the URL is `/as2receive`.
    Set it to `/` explicitly to receive at the root URL.
    HTTP and HTTPS services reference the profile through `as2_local_profile`.
    Each service exposes the URL path of its selected local profile.


private_certificate
-------------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: UUID of a *private-certificate* vault item, or empty
:Description:
    Available for `as2-local` profiles.
    Selects the private key and certificate used to sign outgoing messages,
    decrypt received files, and sign MDN responses.
    When empty, the server's default private certificate is used.


trusted_certificates
--------------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: UUID of a *trusted-certificates* vault item, or empty
:Description:
    Available for `as2-partner` profiles.
    The first certificate encrypts outgoing files.
    All certificates can validate signed MDN receipts, allowing certificate rollover.
    The same certificates validate incoming signed files from this partner.
    Configure certificates when the location requests encryption or signed receipts.


url
---

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: HTTP or HTTPS URL
:Description:
    Available for `as2-partner` profiles.
    The partner endpoint receiving outgoing files.
    Leave empty when no outgoing AS2 messages are sent to this partner.
    HTTPS uses the profile's TLS configuration.


receive_path
------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: Absolute operating system directory path, or empty
:Description:
    Available for `as2-partner` profiles.
    The destination directory for files received from this partner.
    This is an operating system path, independent of account home folders.
    It must be absolute.
    The default group's `create_home_folder` setting controls whether a missing directory is created,
    and its `home_folder_structure` setting controls creation of subdirectories.
    Leave it empty for a partner used only for outgoing transfers.

    SFTPPlus writes each incoming file under a temporary name in this directory and renames it to its final name after validation.
    The destination and all parent path components must not be symbolic links.
    See :doc:`AS2 receiving </operation/as2-server>` for storage requirements.


incoming_username
-----------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: Text
:Description:
    Available for `as2-partner` profiles.
    The HTTP Basic username accepted for incoming AS2 messages from this partner.
    It can differ from `as2_identifier`.
    Configure it with `password` when HTTP authentication is required.
    An empty value does not fall back to the AS2 identifier or an account name.


password
--------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: Password stored as a modular one-way cryptographic hash, or empty
:Description:
    Available for `as2-partner` profiles.
    The password used with `incoming_username` to authenticate incoming AS2 messages.
    An empty value disables password authentication; it does not allow an empty password.
    See :ref:`generate encrypted passwords using admin-commands <generate-encrypted-password>` for creating password hashes.


outgoing_username
-----------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: Text
:Description:
    Available for `as2-partner` profiles.
    Username sent for HTTP authentication to the partner's receiving endpoint.
    Leave empty when the partner does not require HTTP authentication.


outgoing_password
-----------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: Plain text password
:Description:
    Available for `as2-partner` profiles.
    Password sent with `outgoing_username` to the partner endpoint for outgoing AS2 messages.
    Unlike the incoming `password`, this value must be available in plain text so SFTPPlus can authenticate with the remote server.


as2_require_http_authentication
-------------------------------

:Default value: Yes
:Optional: Yes
:From version: 6.3.0
:Values: * Yes
         * No
:Description:
    Available for `as2-partner` profiles.
    Controls whether incoming AS2 messages from this partner require HTTP Basic authentication.
    When enabled, requests must supply the configured `incoming_username` and `password`.
    When disabled, a request without HTTP credentials can select this partner using its `AS2-From` header.
    HTTPS client certificates do not authenticate AS2 requests.


as2_async_mdn_https_trusted_certificates
----------------------------------------

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: * UUID of a *trusted-certificates* vault item
         * Empty
         * `disabled`
:Description:
    Available for `as2-partner` profiles.
    Selects the trusted certificates used to validate the partner's HTTPS server during asynchronous MDN delivery to this partner.
    Leave it empty to disable asynchronous MDN delivery.
    Set it to `disabled` to allow asynchronous MDN delivery without validating the partner's HTTPS server certificate.


as2_check_method
----------------

:Default value: `head`
:Optional: Yes
:From version: 6.3.0
:Values: * `head`
         * `get`
:Description:
    Available for `as2-partner` profiles.
    HTTP method used to check the receiving endpoint before sending files.


.. include:: /configuration/ssl-client.include.rst
.. include:: /configuration/ssl.include.rst
