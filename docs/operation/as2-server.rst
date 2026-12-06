AS2 Server
==========



Introduction
------------

SFTPPlus can receive files using the EDIINT AS2 protocol defined in the
`RFC 4130 <https://tools.ietf.org/html/rfc4130>`_ standard.

This page covers receiving files over AS2.
If you want to send files over AS2, check the :doc:`dedicated HTTP AS2 transfer </operation-client/as2-send>` documentation page.

Received content can be confirmed using the
message disposition acknowledgment (MDN) method defined in
`RFC 8098 <https://www.rfc-editor.org/rfc/rfc8098>`_.

File content can be compressed as defined in
`RFC 5402 <https://tools.ietf.org/html/rfc5402>`_, encapsulated in a
CMS (Cryptographic Message Syntax) MIME entity.


HTTP method
-----------

The AS2 messages should be sent using the `POST` HTTP request verb/method.

The `HEAD` HTTP verb checks whether an AS2 request can authenticate without triggering a file transfer.
It requires non-empty `AS2-From` and `AS2-To` headers; missing headers return `401 Unauthorized`.
When the partner profile requires HTTP Basic authentication, the request must also provide valid credentials.


HTTPS security
--------------

The AS2 connections are secured at the transport layer by the HTTPS protocol.
In this regard, the SFTPPlus AS2 server is configured just like any other HTTPS server.
The SFTPPlus HTTPS server allows transferring files over web browser, AS2, REST, WebDAV by using a shared HTTPS server.
There is no need to set up separate HTTPS servers for each file transfer type.

HTTPS client certificates do not authenticate AS2 requests.

Check the :doc:`dedicated HTTPS server </configuration-server/http-service>` documentation page, to learn more about how to configure the HTTPS security.

For legacy transfers, SFTPPlus allows exchanging AS2 files over an HTTP server.


Configuration example
---------------------

The SFTPPlus HTTPS server can be configured to receive files over AS2.
Select the `as2_local_profile` on the HTTP or HTTPS service, and configure the AS2 URL path on that profile.
The URL path tells SFTPPlus to handle requests there as AS2 messages.

Below is a configuration example.
In the following sections of this page, we will discuss the details of each configuration part and AS2 operation like authentication, encryption, MDN, etc.

The public AS2 site is available at the `https://example.tld/as2receive` URL,
where the `as2receive` URL path is defined by the `as2_receive_name`
configuration option::

    [services/9ac4-1054-f0e4]
    name = HTTPS with AS2 File Transfer Service
    type = https

    as2_local_profile = as2-local-profile-uuid

    [profiles/as2-local-profile-uuid]
    name = ACME local AS2 identity
    type = as2-local
    as2_identifier = ACME Org
    as2_receive_name = as2receive
    private_certificate = as2-server-certificate-uuid

    [profiles/johnd-as2-partner]
    name = John D AS2 partner
    type = as2-partner
    as2_identifier = johnd
    receive_path = C:/AS2/JohnD/receive
    trusted_certificates = johnd-certificates-uuid
    as2_require_http_authentication = no

    [profiles/janer-as2-partner]
    name = Jane R AS2 partner
    type = as2-partner
    as2_identifier = janer
    receive_path = C:/AS2/JaneR/receive
    incoming_username = jane-as2
    trusted_certificates = janer-certificates-uuid
    as2_require_http_authentication = yes

    password = $6$rounds=80000$GE5tScXoFSfkMgBd$cDi7KLiu8X5gKkXC8d9FblkKG46p

    [vault-items/as2-server-certificate-uuid]
    type = private-certificate
    name = AS2 server certificate
    content =
        ----BEGIN RSA PRIVATE KEY-----
        MIICXgIBAAKBgQDOoZUYd8KMYbre5zZIwR+V6dO2+cCYVS46BHbRbqt7gczkoIWh
        EXAMPLE key with different armour
        Wh+QF3UArO8r8RYv3HRcnBjrGh+yEK93wIifVNGgy63FIQ==
        -----END RSA PRIVATE KEY-----
        -----BEGIN CERTIFICATE-----
        MIICaDCCAdGgAwIBAgIBDjANBgkqhkiG9w0BAQUFADBGMQswCQYDVQQGEwJHQjEP
        MORE CERTIFICATE CONTENT
        JZQaMjV9XxNTFOlNUTWswff3uE677wSVDPSuNkxo2FLRcGfPUxAQGsgL5Ts=
        -----END CERTIFICATE-----

    [vault-items/johnd-certificates-uuid]
    type = trusted-certificates
    name = AS2 certificates for partner John D
    content = -----BEGIN CERTIFICATE-----
        MIICpTCCAg6gAwIBAgIIP8vt0MYYvNIwDQYJKoZIhvcNAQELBQAwRjELMAkGA1
        MORE CERTIFICATE CONTENT
        JZQaMjV9XxNTFOlNUTWswff3uE677wSVDPSuNkxo2FLRcGfPUxAQGsgL5Ts=
        -----END CERTIFICATE-----
        -----BEGIN CERTIFICATE-----
        MIICoDCCAgmgAwIBAgIIKk0/vqmeDb4wDQYJKoZIhvcNAQELBQAwODELMAkGA1UE
        MORE CERTIFICATE CONTENT
        6sXcntbQ8jyu8fNCjoVKGUe9gsgZOK2KapWxU7HzvulVQslcOcWG3mM=
        -----END CERTIFICATE-----

    [vault-items/janer-certificates-uuid]
    type = trusted-certificates
    name = AS2 certificates for partner Jane R
    content = -----BEGIN CERTIFICATE-----
        BAYTAkdCMQ8wDQYDVQQKEwZDaGV2YWgxFDASBgNVBAsTC0NoZXZhaCBUZXN0MRIw
        EAYDVQQDEwlsb2NhbGhvc3QwgZ8wDQYJKoZIhvcNAQEBBQADgY0AMIGJAoGBAM6h
        -----END CERTIFICATE-----
        -----BEGIN CERTIFICATE-----
        ulGy7rwJI9Me95aG53BrjMbBKk1qaHuNXa3PJjcgVmPelwPcbzk5Wl4E57dLN+eh
        4Rf/Qyi9HBdtrDf19OzBmBs7W7pO9LPo5/usHlyVAgMBAAGjZDBiMBMGA1UdJQQM
        -----END CERTIFICATE-----

With the above configuration, files received with `AS2-From: johnd` are stored in `C:/AS2/JohnD/receive`.
A file named `invoice.xml` is first written as `TMPCU-<unique-id>-invoice.xml.TMP` in that directory.
SFTPPlus validates its signature against the certificates selected by the `johnd` partner profile before renaming the temporary file to `invoice.xml`.

Files received with `AS2-From: janer` are stored in `C:/AS2/JaneR/receive` using the same temporary naming process.
The partner must authenticate with the incoming HTTP Basic username `jane-as2` and its configured password.
Without valid HTTP credentials, the AS2 messages are rejected.
The `as2_require_http_authentication` option controls this requirement independently for each partner.

Both partners use the service's selected local profile.
They can also receive files through any other HTTP or HTTPS service that has an enabled local AS2 profile.

..  note::
    Encrypted received messages should be encrypted using an RSA key.
    DSA public key-based encryption is not supported.
    Contact us if you need to encrypt AS2 messages using DSA.

When signed files are received,
SFTPPlus validates their signatures using the trusted certificates selected by the partner profile.
Messages from an unknown or disabled partner are rejected.

When encrypted files are received,
SFTPPlus decrypts them using the private key selected by `private_certificate` on the service's `as2-local` profile.

When signed message disposition notifications (MDN) are requested,
SFTPPlus signs them using the same private key from the selected local profile.

If `private_certificate` on the local profile is empty,
SFTPPlus uses the server's default private certificate.
If neither certificate is configured, encrypted messages and requests for signed MDNs are rejected with HTTP status `400` before the file is accepted.

The digest algorithm requested for signing the MDN can differ from the algorithm used to sign the received file.
SFTPPlus validates the file using its signature algorithm and signs the MDN using the requested receipt algorithm.
For signed files, the `Received-Content-MIC` field in the MDN uses the file's signature algorithm.
For example, a file signed with SHA-256 can request an MDN signed with SHA-512,
and the MDN will contain a SHA-256 content MIC.


AS2 message authentication
--------------------------

Create an `as2-partner` profile for each remote trading partner.
The `AS2-From` HTTP header selects an enabled partner profile with a matching `as2_identifier` and a configured receive path.
Outgoing-only profiles do not participate in incoming authentication.
AS2 partners are independent of file transfer accounts.
The service's authentication list, or the server's list when inherited, must include an active application authentication method.
Without one, AS2 partners cannot authenticate, including partners configured to allow anonymous receiving.
Other authentication method types are skipped for AS2 credentials.
Partners inherit the default group's source IP rules, file permissions, file limits, virtual folders, and home folder creation settings.
Settings from a former account or its other groups do not apply.
Use the default group and the HTTP or HTTPS service's connection and security settings to restrict access.

HTTP Basic authentication is required by default.
Set `incoming_username` and a hashed `password` on the partner profile.
The HTTP username can differ from the AS2 identifier.
An empty `incoming_username` or `password` does not permit password authentication.
Outgoing transfers use separate `outgoing_username` and `outgoing_password` settings.
HTTPS client certificates do not authenticate AS2 requests.

To accept messages without HTTP authentication, set `as2_require_http_authentication` to `No` on the partner profile.
The request still needs an `AS2-From` header identifying an enabled partner.
Signed files are checked against that profile's trusted certificates after the complete message is received.
Anyone who knows the partner identifier can attempt to send a message to an accessible AS2 service,
so require HTTP authentication when possible.

For example, this profile accepts messages from `AS2 Trade aMjV9XxNTFO` without HTTP credentials::

    [profiles/partner]
    type = as2-partner
    name = AS2 Trade profile
    as2_identifier = AS2 Trade aMjV9XxNTFO
    receive_path = C:/AS2/Trade/receive
    trusted_certificates = trade-certificates-uuid
    as2_require_http_authentication = No


File storage
------------

Each partner profile defines an absolute operating system `receive_path`.
The SFTPPlus service account must be able to write to that directory.
This path does not use account home folders.
Empty or relative paths prevent incoming AS2 authentication; outgoing transfers can still use the profile.
The default group's `create_home_folder` setting controls whether SFTPPlus creates a missing receive directory.
Its `home_folder_structure` setting controls creation of subdirectories.

Incoming files are written in the receive directory using `TMPCU-<unique-id>-<filename>.TMP` temporary names.
SFTPPlus publishes the final name only after the entire message has been received and validated.
There is no separate pending directory.
An existing destination file remains available until a successful transfer replaces it.
Failed transfers remove their temporary files.
Concurrent transfers to the same destination use separate temporary names and do not block one another.
The last successful transfer replaces the destination file.
If the server stops before cleanup, a temporary file can remain in the receive directory.
A retry uses a new temporary name, so leftover files do not block it.
Deleting leftover temporary files only frees disk space; it is not required before retrying.

The destination and every parent path component must not be symbolic links.
A rejected transfer leaves any existing link and its target unchanged.


File name
---------

SFTPPlus will try to use the `Content-Disposition` HTTP header as the file name of the received AS2 message.

If no `Content-Disposition` header is found in the AS2 request describing
the name of the required file, SFTPPlus will store the received data using
the default name `post-upload-{uuid}`, where `{uuid}` is replaced with a unique identifier.
To use a different filename for this case,
define the `post_default_filename` configuration option.

See the :ref:`file name placeholders <http-post-filename-placeholders>` for the variables available in `post_default_filename`.


Async MDN delivery
------------------

Delivery of asynchronous (ASYNC) MDNs is retried 5 times,
waiting 1 minute for the first retry, then 2 minutes,
and waiting 1 minute more with each retry.

The async MDN HTTPS request is made using the same TLS methods and
ciphers configured for the HTTPS service over which the initial AS2 message
was received.

When the remote partner is requesting an async MDN over HTTPS, the remote
HTTPS connection is authenticated using the HTTPS SSL/TLS certificates
configured on the partner profile as `as2_async_mdn_https_trusted_certificates`.

Our recommendation is to set up file transfers with your AS2 partner using
synchronous MDN. This simplifies the network configuration and provides
improved security.

Setting `as2_async_mdn_https_trusted_certificates` to an empty value disables async MDN support entirely.
Setting it to `disabled` allows async MDN but disables the security check of the remote peer's certificate.

Asynchronous MDN response delivery errors will emit a dedicated failure event.

No extra event is emitted on the successful delivery of synchronous or
asynchronous MDNs,
other than the general event for the successful receiving of the AS2 message.
