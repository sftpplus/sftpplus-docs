General configuration
=====================



Introduction
------------

When launched, the server starts a series of file transfer services, using
various file transfer protocols.
It also starts the internal services used by all file transfer services;
for example, the authentication service and the log service.

All services are executed under a single server process.

This page describes general server configuration options and options
affecting all file transfer services.


You can access the section via the 'Server' page in Web Manager.

..  image:: /static/gallery/gallery-test-server.png

----

For text configuration, options affecting all services are grouped inside the
``server`` section.

Below is another sample for the ``server`` section as a text configuration::

    [server]
    __config_version_marker__ = 603
    uuid = 530019d0-92ce-11e2-9e96-0800200c9a66
    name = Short_Name_For_Server
    description = Long text describing the server
    account = sftpplus
    umask = 022
    authentications = 0022b17a-30a0-4b70, ffa9-bd05-51c2-42f1


..  _server-activate-transfers-at-startup:

activate_transfers_at_startup
-----------------------------

:Default value: `yes`
:Optional: Yes
:From version: 6.3.0
:Values: * `yes`
         * `no`
:Description:
    Set to `yes` to enable automatic transfer activation at server startup,
    or `no` to disable it.
    See :ref:`activating and suspending transfers <transfers-activation>` for details.


uuid
----

:Default value: ``single-server-uuid``
:Optional: No
:Values: * An unique identifier among all servers active in a deployment
         * Alphanumeric and dash ('-') character.
           No space characters.
:From version: 2.0.0
:Description:
    The universally unique identifier (UUID) allows the server to be
    identified when multiple servers are active in the same deployment.

    It can be any unique string, but we recommend using the UUID standard
    format.

    When aggregating audit entries (logs) or authentication requests from
    multiple servers, the UUID is used to identify the source server.

    UUIDs are intended to be used for low-level server implementations.
    For a human-readable name, please use the `name` attribute.

..  note::
    Once a UUID is defined, it is not recommended to change it.

    To generate a UUID value, please check the dedicated documentation for
    :ref:`admin-commands generate-uuid <generate-uuid>`.

    For more details, please check `Wikipedia's article on UUID
    <http://en.wikipedia.org/wiki/Universally_unique_identifier>`_.


name
----

:Default value: ``single-server-name``
:Optional: No
:Values: * Human-readable name for this server.
         * This may be a fully qualified domain name (FQDN).
         * Any text.
:From version: 2.0.0
:Description:
    This is a human-readable companion for the UUID.

    As long as the UUID is not changed, you can change the name at any time,
    and the server will still be recognized in a multiple deployment
    architecture.


description
-----------

:Default value: ''
:Optional: Yes
:Values: * Free form text describing this server.
:From version: 2.0.0
:Description:
    This can be used for any free form text attached to this server.
    It can include contact information about the system administrator, comments
    or other details specific to the installation.


product_key
^^^^^^^^^^^

:Default value: Empty
:Optional: Yes
:Values: * Empty
         * `server-only`
         * `client-only`
:From version: 4.21.0
:Description:
    The current version of SFTPPlus doesn't require any product key in order to operate.
    Both server-side and client-side functionalities are available inside
    the same product.
    This configuration is here to prepare for the introduction of a `product key` in the next major release.

    This configuration option can now be used to simplify the available configuration options from the web management interface.

    Set this value to `server-only` to only see the configuration options relevant to file transfer servers operations.

    Set this value to `client-only` to only see the configuration options relevant to automated client transfer operations.

    Managed file transfer configuration options like the event handler or the activity audit are always available from the web console.


account
-------

:Default value: ``sftpplus``
:Optional: Yes
:Values: * A user under which the server will operate.
         * Empty
:From version: 1.6.0
:Description:
    This is a system account used by the server to run its main operations with
    restricted privileges on Unix-like systems.

    To disable running the server under a dedicated account leave this
    value empty.

..  note::
    This option is ignored on Windows systems, where the server will operate
    under the same account as the one used for starting the server.


umask
-----

:Default value: ``022``
:Optional: Yes
:Values: * Filemask in octal format.
:From version: 1.7.0
:Description:

    User mask file permissions (filemask) used for creating
    new files and folders on the server.

    When creating new files, the server will use the 0666 mode, masked with
    the value of umask.

    When creating new folders, the server will use the 0777 mode, masked with
    the value of umask.

..  note::
    This option is ignored on Windows systems.


authentications
---------------

:Default value: `DEFAULT-AUTHENTICATION`
:Optional: Yes
:Values: * List of authentication UUIDs.
:From version: 2.10.0
:To version:
:Description:
    Comma-separated list of UUIDs with global authentication methods enabled on
    this server.

    The list should be ordered by priority.
    The server will try to use the first authentication from the list, and
    continue with the next method if the user is not accepted.

    When not present, it defaults to the SFTPPlus embedded authentication.

..  note::
    When a service defines its own authentication list, this global
    configuration is ignored.


password_minimum_strength
-------------------------

:Default value: `4`
:Optional: Yes
:Values: * 0
         * 1
         * 2
         * 3
         * 4
:From version: 3.43.0
:To version:
:Description:
    This defines the minimum strength element of the password policy
    applied when setting passwords through Web Manager.

    The strength of a password is computed based on the `zxcvbn` password strength estimator.

    The available values are from `0` to `4` where `0` is a weak password
    while `4` is a password which is considered strong.

    It accepts many password styles as long as it detects sufficient complexity.
    Passphrases are rated highly given enough uncommon words, keyboard patterns are ranked based on length and number of turns, and capitalization adds more complexity when it's unpredictable.

    Password composition policies are not used.
    Rules like "passwords must contain three of lower, upper, numbers, symbols" are not used to decide the strength of the password.

    The following minimum lengths are defined for each strength level:

    * 0 - no length limit.
    * 1 - 4 characters
    * 2 - 7 characters
    * 3 - 9 characters
    * 4 - 11 characters

    This does not enforce the policy for already defined passwords or
    for passwords defined outside of SFTPPlus, such as OS passwords.


password_minimum_length
-----------------------

:Default value: `8`
:Optional: Yes
:Values: * Number
:From version: 3.43.0
:To version:
:Description:
    This defines the minimum length element of the password policy
    applied when setting passwords through Web Manager.

    This does not enforce the policy for already defined passwords or
    for passwords defined outside of SFTPPlus, such as OS passwords.

    Set it to `0` to disable password length checking.


password_character_requirements
-------------------------------

:Default value: No requirements
:Optional: Yes
:Values: * comma-separated list of the following values
         * `lowercase`
         * `uppercase`
         * `digit`
         * `symbol`
         * `disabled`
:From version: 5.24.0
:To version:
:Description:
    This defines the character composition requirements for passwords when setting passwords.

    Leave empty to have no character type requirements.

    You can configure it with a comma-separated list of the following values:

    * `lowercase` - at least one lowercase character is required.
    * `uppercase` - at least one uppercase character is required.
    * `digit` - at least one digit is required.
    * `symbol` - at least one symbol character is required.
    * `disabled` - disables character composition requirements.
      Has the same effect as leaving the configuration empty.

    Multiple character requirements can be combined together, for example `lowercase, uppercase, digit` means that at least one lowercase character, one uppercase character and one digit are required.

    This does not enforce the policy for already defined passwords or
    for passwords defined outside of SFTPPlus, such as OS passwords.

    By default, no character composition requirements are enforced.

    ..  note::
        We recommend using the `password_minimum_strength` and `password_minimum_length` options to enforce a strong password policy, rather than this option.


password_history
----------------

:Default value: `8`
:Optional: Yes
:Values: * Number
:From version: 4.10.0
:To version:
:Description:
    This defines the number of unique new passwords that must be associated
    with a user account before an old password can be reused.

    Set it to `0` to disable the password history policy.

    If `password_history` was previously enabled and is now disabled,
    updating the password for an account will clear the history
    of previously used passwords for that account.


password_hashing_scheme
-----------------------

:Default value: `crypt-sha512`
:Optional: Yes
:Values: * `crypt-sha512`
         * `crypt-sha256`
         * `pbkdf2_sha512`
         * `pbkdf2_sha256`
:From version: 3.51.0
:To version:
:Description:
    This defines the function used to hash the passwords of the
    internal SFTPPlus user and administrator accounts. Not
    applicable for OS accounts.

    The following hash functions are supported:

    * `crypt-sha512` - Unix Crypt SHA-512
    * `crypt-sha256` - Unix Crypt SHA-256
    * `pbkdf2-sha512` - RSA PKCS #5 based on SHA-512
    * `pbkdf2-sha256` - RSA PKCS #5 based on SHA-256

    For more info see the dedicated
    :doc:`Modular Crypt Password Hashing </standards/cryptography>` section
    from our Supported Cryptographic Standards documentation page.


tls_private_certificate
-----------------------

:Default value: Empty
:Optional: Yes
:Values: * UUID of a `private-certificates` vault item.
         * Empty
:From version: 5.20.0
:Description:
    The default private key and certificate to be used by components for TLS communication.

    This certificate is sent to the remote peer during the SSL/TLS handshake process.

    When left empty, no default certificate is used.


ssh_server_keys
---------------

:Default value: Empty
:Optional: Yes
:Values: * UUID to SSH private key vault item.
         * Empty
:From version: 5.20.0
:Description:
    One or more SSH private keys used by default for the SSH-based services (SFTP/SCP).
    These are used as SSH server host keys.


proxy
-----

:Default value: ''
:Optional: Yes
:Values: * `URI` like expression.
         * `connect://12.342.421.2:3128`
:From version: 5.14.0
:Description:
    This configures the default proxy used by SFTPPlus to connect to HTTP/HTTPS
    servers.

    For now, only the HTTP/1.1 CONNECT tunneling proxy method is supported.

    Leave it empty to not use a proxy.


blocking_filesystem
-------------------

:Default value: No
:Optional: Yes
:Values: * Yes
         * No
:From version: 5.5.0
:Description:
    When handling files from the local filesystem of the operating system,
    SFTPPlus assumes files are always available and filesystem operation is not blocking.

    When using non-local filesystem,
    especially high-latency ones like a slow NFS server,
    it can happen that filesystem operations are blocking, which might have the side-effect
    of apparently freezing SFTPPlus.

    In such cases, set this configuration to `Yes` to improve the responsiveness of SFTPPlus.

    ..  note::
        The current SFTPPlus version only supports blocking filesystems for the server-side SFTP protocol.
        Support for more protocols will be added in future releases.

    ..  attention::
        Enable this option has an important performance penalty of about 70%.


failover_interval
-----------------

:Default value: 0
:Optional: Yes
:From version: 5.13.0
:Values: * Number of seconds
:Description:
    This is the number of seconds used to increase the `stable_interval` configuration option for all transfers and filesystem monitors on this node.

    This allows configuring *primary* and *secondary* nodes, in which the transfer are first executed on the primary node. If the primary node fails to transfer the files, the secondary node will try to transfer the files again with a delay configured via the `failover_interval`.

    You should set this to `0` for the *primary node*.

    This is primarily designed to be used as part of cluster operations.
    For more details, see the
    :doc:`transfers cluster </cluster/transfers>` documentation page.
