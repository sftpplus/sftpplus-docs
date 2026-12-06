Accounts configuration
======================

SFTPPlus supports application accounts, operating system accounts,
and delegated accounts authenticated by an identity provider.



Introduction
------------

The account's configuration, as defined at login time,
is used during the entire file transfer session.
Users need to re-authenticate to use an updated configuration.

SFTPPlus specific / application / virtual accounts are defined inside the
main configuration file.

Accounts for which the authentication is provided by the operating system can
also be defined inside the main configure file to augment or overwrite
the account configuration provided by the operating system.
For example, you can authenticate an account using the operating system, but
once authenticated use a different home folder, other than the one provided by
the operating system.

Each account has a dedicated folder, called the `home folder`, which can be
accessed using one of the available file transfer protocols.

..  warning::
    For security reasons, by default, SFTPPlus will restrict
    access of each user to only the files and folders located inside the home
    folder.

..  note::
    Account names and passwords longer than 150 characters
    are not allowed by SFTPPlus.
    Generating passwords longer than 128 characters is not possible either.
    These restrictions prevent denial of service attacks.


Configuring administrators
--------------------------

Administrators are only dedicated to accessing the Web Manager.
For documentation around configuring administrators, please go to
:doc:`the Administrators section</administration/administrators>`.


Adding a new account via Web Manager
------------------------------------

Accounts can be added or changed via Web Manager.
Options will differ depending on which account type is used.

..  figure:: /static/gallery/gallery-add-account-light.png
    :figclass: light-only
    :alt: Adding the JaneR account in Web Manager, light theme.

..  figure:: /static/gallery/gallery-add-account-dark.png
    :figclass: dark-only
    :alt: Adding the JaneR account in Web Manager, dark theme.


Adding a new account via text configuration
-------------------------------------------

Accounts can be added or changed by editing the configuration file.

Configurations for each account are grouped inside an account section.
A section name is prefixed by an ``accounts/`` text followed by the account's
universally unique identifier (UUID), all surrounded by square
brackets.

The account's UUID can be any unique string used to identify the account.
Once defined, the UUID should not be changed.

For more information about UUIDs, please see
:doc:`the dedicated UUID documentation </configuration/introduction>`.

The following example defines two accounts, one called ``john``,
which is an application type account associated to the default group (explicit group not configured),
and another named ``anna``, which is an account authenticated by the operating system and it has explicit association with 2 groups::

    [accounts/92ad5b32-d8d7-4ed8-94e1-dbb9f01383f4]
    name = john
    enabled = Yes
    password = $5$H9V1qKBj/2Xx7tTT$xEvdSQWQ94G3okDS2XCnJ580I2W7X
    home_folder_path = /path/to/john
    default_permissions = allow-read
    path_permissions =

    [accounts/745fff10-4370-4d75-a172-21819046c76f]
    name = anna
    description = Account that is a member of multiple groups.
    type = os
    group = 01d2e30b-05f7, 9e3c5562-9b86
    enabled = Yes
    home_folder_path = /path/to/anna/files
    default_permissions = inherit
    path_permissions =

Each configuration option available for an account or a group is explained
in the following sections.


New accounts
------------

Adding a new account is done by creating a new section inside the
configuration file.

For example, to add a new account named ``mark``::

    [accounts/514e5b73-e9a4-46ce-a9c0-96c3d7eabf3b]
    name = mark
    enabled = Yes
    type = application
    group = fb40336d-8e5b-4275-950e-5f76fc387281
    description = DESCRIPTION_OR_MORE_DETAILS
    home_folder_path = /PATH/TO/USER/HOME
    password = $5$H9V1qKBj/2Xx7tTT$xEvdSQWQ94G3okDS2XCnJ580I2W7X
    default_permissions = allow-read, allow-write
    path_permissions =


Application accounts configuration
----------------------------------

Application accounts are special accounts only available inside the SFTPPlus
application.

All application accounts will be mapped inside the operating system to
the operating system account configured using the ``server`` account
configuration option.

If no group is defined for an application account, it will be attached to
the `DEFAULT_GROUP` group.

..  note::
    It is highly recommended to define an explicit group
    (other than the `DEFAULT_GROUP`) for each application account.
    This will make the configuration file much easier to understand by removing
    any implicit behaviour associated with an unspecified group.


Operating system accounts configuration
---------------------------------------

SFTPPlus allows operating system accounts to access their files
once they are authenticated by providing a set of valid credentials.

The OS accounts are mapped to the authenticated OS user.
The low level file access rights will be enforced by the operating
system permissions based on the OS user and not the SFTPPlus service user.

When an operating system account creates new files or folders, the ownership
for those files or folders will be set to that account.

..  note::
    On Windows, if an account is a member of the Administrators group, the
    owner will be set to the `Administrators` Group.

For operating system accounts, SFTPPlus will validate the user's
credentials against the operating system authentication mechanism.

An operating system account can be configured to use the same home
folder as the one provided by the operating system.
Or it can be configured to use a custom home folder, specific for file transfer
operations.

By default, the OS authentication method allows accounts not defined in the SFTPPlus configuration,
subject to its `allowed_groups` restrictions.
Set its `allow_only_configured_users` option to `Yes`
to require an account configured with `type = os` for each file-transfer user.
Accounts without explicit SFTPPlus configuration use the group association rules
configured for the OS authentication method.

For Domain Controller accounts, the username must be provided in the
user principal name (UPN) format: `USERNAME@EXAMPLE.COM`


.. _delegated-account-configuration:

Delegated account configuration
--------------------------------

A delegated account is configured in SFTPPlus and delegates authentication to an identity provider.
SFTPPlus defines the account's groups, home folder, and access permissions.

Set `type = delegated`.
Any authentication method supporting delegated identities can use this configuration when its verified identity matches `external_account_association`.

For Google Identity, replace the example user ID `123456789012345678901` below with the user's actual Google ID.
See :ref:`google-identity-user-id` for lookup instructions.
This example uses the default `account_mapping = only-id`::

    [accounts/514e5b73-e9a4-46ce-a9c0-96c3d7eabf3b]
    name = jane@example.com
    enabled = yes
    type = delegated
    external_account_association = 123456789012345678901
    groups = ccac2941-261d-4797-af5f-b4fd1453bf59
    home_folder_path = /srv/transfers/jane
    default_permissions = allow-read, allow-write
    source_ip_filter =

..  FIXME:5585:
    Remove this distinction once all account types use `groups` instead of `group`.

..  note::
    Delegated accounts use `groups` to list their group UUIDs.
    The `group` option used by other account types is not supported.


Common account configuration options
-------------------------------------

Most of the configuration options available for an account are optional.
When a configuration option is not explicitly defined inside an account
section, the default value for that option will be applied.

Some of the configuration options can also take the `Inherit` value.
In this case, the value for this option will be defined based on the group
configuration.
More information about available group options can be found in the
:doc:`Groups configuration <groups>` documentation.

Here are some examples::

    [accounts/92ad5b32-d8d7-4ed8-94e1-dbb9f01383f4]
    name = john
    enabled = yes
    type = application
    group = ccac2941-261d-4797-af5f-b4fd1453bf59
    password = $5$H9V1qKBj/2Xx7tTT$xEvdSQWQ94G3okDS2XCnJ580I2W7X
    home_folder_path = c:\Users\John\transfer_files
    create_home_folder = yes
    ssh_authorized_keys_path = c:\Users\John\authorized_keys

    [accounts/514e5b73-e9a4-46ce-a9c0-96c3d7eabf3b]
    name = mark
    enabled = yes
    type = os
    group = 0a3f3aa7-50d2-44ef-9456-4f0beb69cf7d
    home_folder_path = /home/mark/transfer_files
    create_home_folder = Inherit
    ssh_authorized_keys_path = /home/mark/.ssh/authorized_keys

    [accounts/459245-7ea4-49ce-e4c0-98d3d7eabf3b]
    name = mike
    enabled = yes
    type = application
    group = ccac2941-261d-4797-af5f-b4fd1453bf59
    home_folder_path = /home/mike/
    ssh_authorized_keys_content = ssh-rsa AAAAB3NzaC1yc2EAAAADAQAB mike@comment


name
^^^^

:Default value: ''
:Optional: No
:From version: 2.0.0
:Values: * Any text.
:Description:
    Human-readable short string used to identify this account.

    It is used as the login name in the authentication process.


enabled
^^^^^^^

:Default value: `Yes`
:Optional: Yes
:From version: 1.6
:Values: * `Yes`
         * `No`
:Description:
    This option specifies whether or not this account is enabled.

    This option is overwritten by the group configuration option.
    If the group associated with this account is disabled, the account is also
    disabled, no matter what value is defined in the account's configuration
    option.
    If a role has been disabled, the administrator associated with that
    role will still be enabled.
    However, it will show an authentication failed message when a login attempt
    is made.


type
^^^^

:Default value: `application`
:Optional: Yes
:From version: 1.6
:Values: * `application`
         * `os`
         * `delegated` (since 6.3.0)
:Description:
    This option specifies the type of the account.

    * Accounts of type `application` are defined entirely by the server
    * Accounts of type `os` are defined in the operating system, but
      some more attributes can be added when used in SFTPPlus.
    * Accounts of type `delegated` are authenticated by an identity provider,
      with access permissions defined in SFTPPlus.

    ..  warning::
        In cluster mode, do not manually change an account's `type` in the INI file without also assigning a new UUID to its `accounts/UUID` section.
        Cluster synchronization does not change the type of an existing account with the same UUID.
        Nodes can retain the previous account type and its local credentials.

        Update any references to the old UUID and synchronize all nodes so that the old account is removed and the replacement is created.


external_account_association
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 6.3.0
:Values: * Remote user ID or username, one per line.
:Description:
    Explicit external identities associated with this delegated account.
    The authentication method's `account_mapping` controls whether usernames are accepted alongside IDs.
    Google Identity uses the ID token's `sub` as the remote user ID.
    With **Google users mapping** set to **Names or IDs** (`account_mapping = name-or-id`), entries can also match the verified Google email address exactly.
    See :ref:`google-identity-user-id` for lookup instructions.
    Prefer IDs because usernames can change or be reassigned.

    With **Names or IDs**, the local **Name** (`name`) can also match the verified Google email address exactly.
    This additional match applies only to delegated file-transfer accounts.

    ..  note::
        This option is available only for delegated accounts.


groups
^^^^^^

:Default value: `DEFAULT_GROUP`
:Optional: Yes
:From version: 6.3.0
:Values: * Group UUID.
         * Comma-separated list of group UUIDs.
:Description:
    Groups associated with a delegated account, in priority order.
    The first group supplies inherited account settings.

    ..  note::
        This option is available only for accounts with `type = delegated`.


group
^^^^^

:Default value: `DEFAULT_GROUP`
:Optional: No
:From version: 1.8.2
:Values: * UUID of the group associated with this account.
         * Comma separated list of group UUID (Since 4.18.0)
:Description:
    This option specifies the group or the list of groups to which this account
    is associated.

    ..  note::
        This option is available for application and operating system accounts.
        Delegated accounts use `groups` instead.

    The first configured group is considered the primary group.

    ..  note::
        The value is the group's UUID and not the group's name.
        This allows renaming the group without having to update the
        configuration for all the accounts associated with the group.


description
^^^^^^^^^^^

:Default value: ''
:Optional: Yes
:From version: 1.7
:Values: * Any character string.
:Description:
    This is a human-readable text that describes the entity
    using this account or the purpose of the account.

    Example::

        [accounts/92ad5b32-d8d7-4ed8-94e1-dbb9f01383f4]
        name = john
        description = Incoming files from John Doe as part of ACME Inc.


email
^^^^^

:Default value: ''
:Optional: Yes
:Available since: 3.43.0
:Values: * Email address
         * Comma-separated email addresses (Since 5.1.0)
:Description:
    Email address associated with this account.

    One or more email addresses can be configured, separated by commas.


created
^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 4.12.0
:Values: * ISO 8601 date
         * ISO 8601 combined date and time
         * ISO 8601 combined date, time, and timezone
:Description:
    This records the date and time when this account was created.

    Date and time are defined in ISO 8601 format for combined date and time.
    Beside the standard format ``YYYY-MM-DD HH:MM:SSZ`` in UTC, it supports
    a few relaxed formats like:

    * YYYY-MM-DD
    * YYYY-MM-DD HH:MM:SS
    * YYYY-MM-DD HH:MM:SS+hh
    * YYYY-MM-DD HH:MM:SS+hh:mm

    When no timezone is defined, it will use the local timezone.

    When no time is defined, it will assume the time as 00:00:00 (midnight).

    When a date is defined, it needs to have the full year, month and day.


home_folder_path
^^^^^^^^^^^^^^^^

:Default value: `Inherit`
:Optional: Yes
:From version: 1.6
:Values: * A path to a folder located in the operating system's file system.
         * `${OS_HOME}` - to use the home folder path provided by the
           operating system.
         * `Inherit`

:Description:
    This option specifies the base path to the account's home folder.
    The home folder is used as the initial folder for new connections.

    When defined, it should be defined as an absolute path.

    When this option is set to `Inherit`, the value defined for the
    account’s primary group will apply.
    For a better understanding, please follow the :ref:`explanations
    and examples on proprieties inheritance <inherited-home-folder-path>`.

    ..  note::
        On Linux and macOS systems, the home folder path is case-sensitive,
        to match the file system provided by the operating system.

    ..  note::
        For domain accounts, the server cannot automatically create missing
        Windows home folders, also known as *user profiles*.
        Because of this, you cannot use `${OS_HOME}` placeholder
        when configuring the `home_folder_path` for a domain account.

        For domain accounts, a regular folder can be set as
        `home_folder_path`.
        The folder can be automatically created, just as for regular accounts.


file_write_size
^^^^^^^^^^^^^^^

:Default value: `Inherit`
:Optional: Yes
:From version: 5.1.0
:Values: * Number of bytes
         * `Inherit`

:Description:
    ..  note::
        This option cannot be configured per account for delegated accounts.
        Delegated accounts inherit this setting from their primary group.

    Maximum size in bytes allow when writing / uploading data for a single file.

    Set to `inherit` to use the limit defined in the primary group associated
    to this account.


required_credentials
^^^^^^^^^^^^^^^^^^^^

:Default value: `inherit`
:Optional: Yes
:From version: 4.10.0
:Values: * `password`
         * `ssh-key`
         * `password, ssh-key`
         * `any`
         * `Inherit`
:Description:
    ..  note::
        This option cannot be configured per account for delegated accounts.
        Delegated accounts inherit this setting from their primary group.

    This defines the set of valid credentials required for authenticating this
    account.

    Set it to `password` to authenticate the account once it provides a valid
    password.

    Set it to `ssh-key` to authenticate the account once it provides a valid
    SSH key.
    The provided key is checked against all SSH keys from the configured list.

    Set it to `password, ssh-key` to authenticate the account only if
    it provides both a valid password AND a valid SSH key.

    Set it to `any` to authenticate the account once it provides
    any type of credentials, e.g. a valid password OR a valid SSH key.

    When this option is empty or set to `Inherit`,
    the value defined for the account's primary group applies.


ssh_authorized_keys_path
^^^^^^^^^^^^^^^^^^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 1.7.0
:Values: * Path to a file on the local filesystem.
         * Path to a directory on the local filesystem.
         * Empty
         * `Inherit`
:Description:
    ..  note::
        This option cannot be configured per account for delegated accounts.
        Delegated accounts inherit this setting from their primary group.

    This option specifies whether or not the server will permit
    access using a list of public SSH keys retrieved from the specified file
    or from any file found inside the specified directory path.

    When configured as a single file,
    it can contain multiple public SSH keys in OpenSSH format,
    each key on a separate line.

    When configured as a path to a folder,
    it will read all files found in that folder, and try to load
    SSH public keys from each of them.
    The public keys can be stored in any standard format
    (OpenSSH, Tectia SSH, PuTTY, etc).

    The files should be readable by the account under which the SFTPPlus
    process operates.

    Failure occurs if private keys are found in the configured path.

    More details about SSH key authentication can be found
    :ref:`in the dedicated section <ssh-key-authentication>`.

    To disable reading SSH public keys from local files let it empty.

    This feature is not available in Windows for local or domain accounts.
    Use application accounts for implementing SSH key-based authentication on
    Windows.

    When this option is set to `Inherit`, the value defined for the account's
    primary group will apply.
    For a better understanding, please follow the :ref:`explanations
    and examples on proprieties inheritance <inherited-home-folder-path>`.


ssh_authorized_keys_content
^^^^^^^^^^^^^^^^^^^^^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 2.9.0
:Values: * SSH public key line in OpenSSH public key format.
         * X.509 SSL/TLS certificate.
         * Empty
:Description:
    This option specifies the list of valid SSH public keys for this account,
    to be used for `publickey` and `hostbased` authentication method,
    as covered by RFC 4252.

    The public SSH key can also be extracted from an X.509 certificate.
    When that is the case, only a single key per X.509 certificate is supported.

    To disable reading SSH public keys through this configuration option,
    leave it empty.

    You can configure multiple public keys in the following way::

        [accounts/92ad5b32-d8d7-4ed8-94e1-dbb9f01383f4]
        ssh_authorized_keys_content =
            ssh-rsa KEY_CONTENT_1 user1@comment
            ecdsa-sha2-nistp256 KEY_CONTENT_2 user2@comment

    ..  warning::
        When configuring multiple public keys, use one key per line in OpenSSH format.

    For Web Manager instructions, see
    :ref:`SSH key authentication <operation-sftp-ssh-key-authentication>`.


source_ip_filter
^^^^^^^^^^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 3.45.0
:Values: * IP address access control rules
         * CIDR range access control rules
         * Country code access control rules
         * ASN access control rules
         * Empty

:Description:
    Restricts the source IP addresses from which this account can authenticate.
    Leave empty to rely on the associated group filters.
    A nonempty filter denies unmatched addresses; group association checks still apply.

    See :doc:`source IP filtering </configuration-auth/source-ip-filter>` for rule syntax, evaluation behavior, and examples.


allow_certificate_authentication
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

:Default value: `Yes`
:Optional: Yes
:From version: 1.8.1
:Values: * `Yes`
         * `No`
         * `Inherit`
:Description:
    ..  note::
        This option cannot be configured per account for delegated accounts.
        Delegated accounts inherit this setting from their primary group.

    Allow this account to authenticate using SSL certificates.

    Certificates need to be issued using the same Common Name field (CN) as
    the account name.

    If SSL certificate-based authentication is not enabled, accounts will have
    to use other means of authentication.

    When this option is set to `Inherit`, the value defined for the account's
    primary group will apply.


default_permissions
^^^^^^^^^^^^^^^^^^^

:Default value: `inherit`
:Optional: Yes
:From version: 6.1.0
:Values: * Comma separated list of permissions
         * `inherit`
:Description:
    Default permissions for this account.
    For supported permissions, enforcement, and inheritance details, see :doc:`path-permissions`.


path_permissions
^^^^^^^^^^^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 6.1.0
:Values: * Path matching expression followed by comma separated permissions, one rule per line
         * Empty
:Description:
    Additional path rules for this account.
    These rules take precedence over inherited group path rules.

    For the rule format, inheritance, and precedence, see :doc:`path-permissions`.


virtual_folders
^^^^^^^^^^^^^^^

:Default value: `inherit`
:Optional: Yes
:From version: 4.5.0
:Values: * Comma-separated values of virtual path to real path mappings.
         * List of virtual path rules, one mapping per line.
         * `inherit`
         * Empty.
:Description:
    By defining one or more virtual folders,
    you can allow access to selected files that are located outside an account's locked home folder.

    This is a comma-separated list of values containing two elements - the virtual path and the real path.

    For more details and examples on how to configure virtual folders,
    see the
    :doc:`filesystem access documentation</operation/filesystem-access>`.

    Leave it empty to not have any virtual folders.

    Set it to `inherit` to use the virtual folders from the associated groups.

    Accounts that inherit this configuration and are associated with
    multiple groups will be configured by appending all the virtual
    folders defined for each of the associated groups.


expire_datetime
^^^^^^^^^^^^^^^

:Default value: `None`
:Optional: Yes
:From version: 3.27.0
:Values: * ISO 8601 date
         * ISO 8601 combined date and time
         * ISO 8601 combined date, time, and timezone
:Description:
    This defines the date and time after which the account will no longer be
    authorized.

    By default, this is an empty value which will cause the account to never
    expire.

    Date and time are defined in ISO 8601 format for combined date and time.
    Beside the standard format ``YYYY-MM-DD HH:MM:SSZ`` in UTC, it supports
    a few relaxed formats like:

    * YYYY-MM-DD
    * YYYY-MM-DD HH:MM:SS
    * YYYY-MM-DD HH:MM:SS+hh
    * YYYY-MM-DD HH:MM:SS+hh:mm

    When no timezone is defined, it will use the local timezone.

    When no hour is defined, it will assume the time as 00:00:00 (midnight).
    When no minute or seconds are defined, it will assume them as 00.

    When a date is defined, it needs to have the full year, month and day.


amend_write_name
^^^^^^^^^^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 3.30.0
:Values: * `uuid-prefix`
         * `Inherit`
         * Empty
:Description:
    ..  note::
        This option cannot be configured per account for delegated accounts.
        Delegated accounts inherit this setting from their primary group.

    This configuration adds the option to transparently amend the file
    name used during a file write request (write new file or append).

    Set it to `uuid-prefix` to have a UUID version 4
    prefixed to the file name.

    Remote clients are unaware of the file name being changed.
    They will make a request to upload a file with name
    ``/parent/REPORT.CSV`` and
    in the background, the SFTPPlus server will store it on disk as
    ``/parent/f1efde05-9b54-4fd7-a6cb-9fffc62cc631-REPORT.CSV``.

    When this is enabled, the write request will prevent any overwriting
    actions.
    If a file with the randomly generated name already exists, the write
    request will fail.

    When this is enabled, any request to write the file in any way
    (write new file, append, or write updates) will result in a new file
    being creating and the specific write request to be ignored.

    When this option is set to `Inherit`, the value defined for the account's
    primary group will apply.

    Leave it empty to not amend the file names for the upload requests.


create_home_folder
^^^^^^^^^^^^^^^^^^

:Default value: `Inherit`
:Optional: Yes
:From version: 1.6.0
:Values: * `Yes`
         * `No`
         * `Inherit`
:Description:
    ..  note::
        This option cannot be configured per account for delegated accounts.
        Delegated accounts inherit this setting from their primary group.

    This option specifies whether or not the server should create
    the home folder for an account, in the case that it is missing.

    If this option is set to `No`, the server will not allow users for which
    the home folder is not already created.
    When set to `Yes`, the server will try to create missing home folders for
    users that are successfully authenticated.

    When this option is set to `Inherit`, the value defined for the account's
    primary group will apply.
    This is the default for accounts that omit `create_home_folder` starting
    with version 6.1.0.
    Set it to `No` on an account to keep home folder creation disabled when
    its primary group enables it.

    For application accounts, new home folders are created using the
    same account under which the server is executed.
    They will be owned by the server's service account.

    For operating system accounts, the home folders are owned by the associated
    OS accounts.
    On Windows systems, they are created by the OS together with
    the associated Windows Profile.
    On Unix-like systems, they are created by the root account,
    and the permissions are changed to the associated OS account.

    ..  warning::
        On Windows operating systems, for domain accounts for which
        `home_folder_path` is defined as `${OS_HOME}`, the server will
        not be able to create a missing home folder.
        The server will still be able to create missing home folder when using
        custom home folder paths.


disable_on_inactivity
^^^^^^^^^^^^^^^^^^^^^

:Default value: `inherit`
:Optional: Yes
:From version: 4.32.0
:Values: * Number of days.
         * `Inherit`
:Description:
    Number of days after which the account is automatically disabled,
    if there was no successful authentication for it.

    ..  note::
        This option is available for application and delegated accounts.

    When set to `0`, the account is never disabled.

    When this option is set to `Inherit`, the value defined for the account's
    primary group is applied.

    ..  note::
        The condition under which the account is auto-disabled is also controlled by the `account_auto_disable_grace_interval` option,
        from the `analytics` resource.
        If the account was recently changed, it is not automatically disabled,
        even if there are no recent logins.


Configuration options available to application accounts
-------------------------------------------------------

Some configuration options are only available for application accounts.


password
^^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 1.6.0
:Values: * Password stored as modular one-way cryptographic hash function.
         * Empty field to disable the password.
:Description:
    This option specifies the password used for authenticating this account.

    In order to make use of the secure hash algorithm,
    please check how to :ref:`generate encrypted
    passwords using admin-commands
    <generate-encrypted-password>`.

    When the password is left blank,
    the account will not be able to authenticate with an empty password,
    even if the `enabled` option is set to `yes`.

    ..  note::
        This option is available only for application accounts.
        Manage passwords for delegated accounts with the identity provider.


multi_factor_authentication
^^^^^^^^^^^^^^^^^^^^^^^^^^^

:Default value: Empty
:Optional: Yes
:From version: 4.0.0
:Values: * OTP Authentication URL
         * Empty.
:Description:
    ..  note::
        This option is available only for application accounts.
        Manage multi-factor authentication for delegated accounts with the identity provider.

    This option specifies the One-Time Password shared secret associated
    with this account, stored as an `otpauth://` URI, as defined by
    the `Google Authenticator Key URI Format
    <https://github.com/google/google-authenticator/wiki/Key-Uri-Format>`_.

    More information on 2-step / 2-factor (2FA) authentication is available in the
    :doc:`cryptography guide </standards/cryptography>` page.


password_lifetime
^^^^^^^^^^^^^^^^^

:Default value: `inherit`
:Optional: Yes
:From version: 3.46.0
:Values: * Number of days.
         * `Inherit`
:Description:
    ..  note::
        This option is available only for application accounts.

    Number of days for which a password is valid.

    Once a new password is set, it is valid for the configured number of
    days.

    If the password is not changed for the configured number of days,
    the account is automatically disabled.
    To re-enable it, a new password needs to be set by an administrator.

    When this option is set to `Inherit`, the value defined for the account's
    primary group will apply.

    ..  note::
        To allow users to change their own passwords, make sure
        `allow_own_password_change` is enabled in the associated group.


home_folder_delete_on_expire
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

:Default value: `0`
:Optional: Yes
:From version: 5.25.0
:Values: * Number of seconds.
:Description:
    ..  note::
        This option is not available for delegated accounts.
        Their home folders are not automatically deleted on expiration.

    Number of seconds after the account expiration time when the account home
    folder is deleted.

    When set to `0`, the account home folder is not deleted.

    The delete check runs at each `analytics` monitor iteration,
    based on that resource's `monitor_interval` value.

    It applies only to accounts configured in SFTPPlus.

    If `home_folder_path` is inherited, only the primary group is checked.
    Inherited paths starting with `${SHARED}` are skipped.

    After the home folder is deleted, the account is disabled.


last_password_update
^^^^^^^^^^^^^^^^^^^^

:Default value: `0`
:Optional: Yes
:From version: 3.46.0
:Values: * Unix timestamp
:Description:
    ..  note::
        This option is available only for application accounts.

    Unix timestamp for the time of the last password change.

    ..  note::
        This value is automatically updated by SFTPPlus together with the
        main `password` value.
        You should only need to set this value when password expiration
        is enabled and `password` is set via an external process.


Configuration options available to operating system accounts
------------------------------------------------------------

A few configuration options are only available for operating system accounts.


lock_in_home_folder
^^^^^^^^^^^^^^^^^^^

:Default value: `Yes`
:Optional: Yes
:From version: 1.6
:Values: * `Yes`
         * `No`
         * `Inherit`
:Description:
    ..  note::
        This option can be configured only for operating system accounts.
        Application and delegated accounts are always locked inside their home folders.

    Specify whether to restrict file system access to the account's
    home folder.
    When accounts are locked inside the home folder, access to
    files and folders outside the home folder path will be denied, and the home
    folder path will be the root of the available file system.


create_home_folder_owner
^^^^^^^^^^^^^^^^^^^^^^^^

:Default value: `${DEFAULT_OS_USER}`
:Optional: Yes
:From version: 1.6.0
:Values: * Name of an account defined inside the operating system.
         * `${DEFAULT_OS_USER}`
         * `Inherit`
:Description:
    ..  note::
        This option cannot be configured per account for delegated accounts.
        Delegated accounts inherit this setting from their primary group.

    When the server is configured to automatically create missing home
    folders, this option specifies who should be the owner of the newly
    created folder.

    When this option is set to `${DEFAULT_OS_USER}`, the folder owner will be
    set to the default value specified by the operating system.

    When this option is set to `Inherit`, the value defined for the account's
    primary group will apply.


create_home_folder_group
^^^^^^^^^^^^^^^^^^^^^^^^

:Default value: `${DEFAULT_OS_GROUP}`
:Optional: Yes
:From version: 1.6.0
:Values: * Name of a group defined by the operating system.
         * `${DEFAULT_OS_GROUP}`
         * `Inherit`
:Description:
    ..  note::
        This option cannot be configured per account for delegated accounts.
        Delegated accounts inherit this setting from their primary group.

    When the server is configured to automatically create missing home
    folders, this option specifies what group should be associated with the
    newly created folder.

    When this option is set to `${DEFAULT_OS_GROUP}`, the folder group will be
    set to the default value specified by the operating system.

    ..  note::
        On Windows operating system, `${DEFAULT_OS_GROUP}` is defined as
        the *Users* group.
        Please contact us in the case that you need different behaviour.

    When this option is set to `Inherit`, the value defined for the account's
    primary group will apply.
