Send files over AS2
===================

Introduction
------------

This page describes how to configure SFTPPlus to send files to a remote AS2 server.

Check the separate :doc:`reference documentation for AS2</configuration-client/as2>`,
which describes all the configuration options available for an `as2` location.

`AS2` is a file transfer protocol defined on top of the HTTP protocol.

The AS2 protocol specifications from
`RFC 4130 <https://tools.ietf.org/html/rfc4130>`_ define the protocol
as a peer-to-peer **push only** protocol.

You can control when to send (push/upload) files to your AS2 partner.

You can't control the exact time when a file is received and you can't trigger
a receive (pull / download file request) from your AS2 partner.
When you need to receive files from your AS2 partner, they are required to
push those files to you.

If you need to receive files over AS2, you will need to use the HTTP AS2
server protocol as documented on
:doc:`the HTTP AS2 service configuration page </operation/as2-server>`.

This section documents setting up a transfer to send files over AS2.


Setup workflow
--------------

1. Exchange AS2 identifiers and public certificates with your partner.
   Obtain their receiving URL, HTTP credentials if required, and the agreed encryption, signing, and MDN settings.
   Keep your private key on your own server.

2. Import your signing key and certificate and the partner's public certificates into **Keys & Certs**.
   Create a local profile and a partner profile under **AS2 profiles**.
   For HTTPS, configure the partner profile's TLS trust separately from its AS2 message certificates.

3. For files on the local filesystem, configure sending from the partner profile.
   Create or select its associated AS2 location and transfer,
   then configure the local identity, source path, message security, MDN options, monitoring intervals, and archiving.
   These settings belong to the associated location and transfer;
   their configuration pages provide advanced options such as scheduling and asynchronous MDN delivery.
   New associated transfers are enabled and can process files already in the source directory
   as soon as the changes are applied.

4. Save the configuration and test the partner's sending configuration.
   This validates the saved settings without contacting the partner or sending files.
   Send a test file through the transfer to verify message processing and receipt validation.

For a source on a remote location or additional sending configurations,
create an AS2 location and a transfer separately.
Select the local and partner profiles on the location,
and use that location as the transfer's destination.

The first matching AS2 location and the first transfer targeting it are associated automatically during the upgrade to version 6.3
when the partner's `associated_location` and `associated_transfer` options are absent.
Explicit empty values prevent this automatic association.
Matching components are considered in configuration section order.

Profiles can be shared by several locations.
Changes to identity, credentials, certificates, or connection settings require affected locations to restart;
editing a profile's name or description does not.

When a partner profile uses automatic TLS trust discovery or public-key pinning,
starting a location can create a persistent vault item and update that profile's TLS trust setting.
The discovered trust is shared by all locations referencing that partner profile.


Location configuration
----------------------

In order to set up a successful AS2 transfer,
you need to define an AS2 location.

For a successful transfer, it's important to configure matching AS2 identifiers with your partners.

The `as2_identifier` in the partner profile should match the value set with your AS2 partner configuration.

Your own AS2 identifier is defined using `as2_identifier` in the local profile.
It should match the same value as the one set in your AS2 partner configuration.

For example, when your AS2 ID is `ACME-Inc-AS2` and your partner's AS2 ID
is `Ajax-Corp-AS2`, the following SFTPPlus configuration options are required::

    [locations/898e42e8-5800-11ef-a825-8376b75b88a8]
    type = as2
    name = Ajax-Corp Connection

    as2_local_profile = acme-local
    as2_remote_profile = ajax-partner

    [profiles/acme-local]
    type = as2-local
    name = ACME sender
    enabled = Yes
    as2_identifier = ACME-Inc-AS2

    [profiles/ajax-partner]
    type = as2-partner
    name = Ajax recipient
    enabled = Yes
    as2_identifier = Ajax-Corp-AS2
    url = https://as2.ajax-corp.com/as2/inbound


AS2 certificates
----------------

When sending files over HTTPS AS2, you will most commonly have two sets of
SSL certificates:

* HTTPS SSL/TLS file transport certificates. These are usually obtained and
  signed by a trusted 3rd party certificate authority (CA)
* AS2 encryption and signature certificates. These can be self-signed
  certificates.

Using the `as2_send_security` configuration option, you can control whether
files sent by SFTPPlus over AS2 are encrypted and signed, only signed,
only encrypted, or neither signed nor encrypted.

Using the `as2_mdn_receipt` configuration option, you can control whether
to request an MDN receipt confirmation (signed or unsigned) when sending a file.

You can set encryption and digest algorithms via the
`as2_encryption_algorithm` and `as2_signature_algorithm` configuration options.

When sent files are to be signed, SFTPPlus signs them using the private key configured in the vault item specified by the `private_certificate` option in the local profile.

When sent files are to be encrypted,
SFTPPlus encrypts them using the public key from the first partner certificate configured in the vault item specified by the `trusted_certificates` option in the partner profile.

When receiving a signed MDN,
SFTPPlus validates the signature using any of the partner certificates configured in the vault item specified by the `trusted_certificates` option in the partner profile.


MDN Received Content MIC
------------------------

When an MDN is received, the SFTPPlus AS2 client will try to validate the received data against the `Received-Content-MIC` value found in the MDN.

SFTPPlus client will use the digest algorithm defined via `as2_signature_algorithm` to validate the value from `Received-Content-MIC`.

This means that even when you send an unsigned payload or request an unsigned MDN,
you will still need to configure a value for the `as2_signature_algorithm` configuration option.


Archiving MDN receipts
----------------------

When a transfer to an AS2 destination has archiving enabled,
SFTPPlus also archives the received MDN beside the transferred file.
The transfer's `archive_success_path` and `archive_failure_path` options select the archive folder according to the transfer outcome.

The receipt uses the archived file's full name with `.mdn` appended.
For example, an archived file named `invoice.2026-10-14-10-30-00-000000-123.edi`
has a receipt named `invoice.2026-10-14-10-30-00-000000-123.edi.mdn`.
Both files use the same archive folder and timestamp.

When an upload is retried, the archive contains the receipt from the final upload attempt.
No `.mdn` file is created if MDN receipts are disabled or no response is received,
including when an asynchronous MDN times out.

See :doc:`the transfer configuration reference </transfer/transfers>` for archive locations, filenames, and retention settings.


Asynchronous MDN
----------------

Before deploying an AS2 transfer that uses asynchronous MDN,
consider using synchronous MDN delivery.

The configuration of synchronous MDN is much simpler and involves SFTPPlus initiating only outgoing connections,
without having to set up your firewall to allow incoming connections.

..  note::
    Asynchronous MDN is not supported when SFTPPlus is deployed behind a load balancer on which more than 1 node is active at the same time.

To implement asynchronous MDN delivery, SFTPPlus will first send the actual file payload to the remote server and instruct the remote server that asynchronous MDN is configured for this transfer.

The remote AS2 server will then connect back to SFTPPlus over HTTP or HTTPS.
This means that in order to receive the asynchronous MDN message,
SFTPPlus needs to act as an active HTTP/HTTPS server and allow incoming connections.

To receive the asynchronous MDN message, the AS2 location needs to be configured with a reference to the SFTPPlus HTTP/HTTPS server that will handle the incoming connections.

At the same time, the AS2 location needs to be configured with the public full URL of the SFTPPlus HTTP/HTTPS server.

The example below uses the local and partner profiles defined above.
SFTPPlus listens for asynchronous MDNs on HTTPS port 10443 and sends files to the partner at `https://as2.ajax-corp.com/as2/inbound`::

    [services/dd100446-581a-11ef-9afd-ebb75b483ff7]
    enabled = Yes
    name = SFTPPlus HTTPS Server
    type = https
    port = 10443
    as2_local_profile = acme-local

    [locations/898e42e8-5800-11ef-a825-8376b75b88a8]
    name = Ajax-Corp Connection
    type = as2
    as2_local_profile = acme-local
    as2_remote_profile = ajax-partner

    as2_mdn_receipt = async-signed
    as2_async_mdn_server_uuid = dd100446-581a-11ef-9afd-ebb75b483ff7
    as2_async_mdn_url = https://ftp.sftpplus.com:10443/as2receive/mdn

The AS2 location is configured with `as2_async_mdn_server_uuid` containing the reference to the HTTPS server.
The `as2_async_mdn_url` is used to configure the public URL at which the remote AS2 partner can connect back to send the MDN message.

Note that the public DNS name is unknown to the SFTPPlus HTTPS server,
so it needs to be configured in the AS2 location.
The DNS configuration is out of scope for SFTPPlus server configuration.

If the SFTPPlus HTTP server is configured to receive an AS2 message at URL path `/as2receive`, the MDN messages will be received at path `/as2receive/mdn`.

The asynchronous MDN URL is designed to be used as part of the AS2 protocol,
and not designed for manual interaction.
If you try to open the URL in a web browser you will see the message
`Use HTTP POST method to send your request`.
This is expected and can be used to check that the URL is accessible to your AS2 partners.
