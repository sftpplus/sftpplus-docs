.. _conf-resource-email-client:

Email client
============



Introduction
------------

An `email-client` allows SFTPPlus to send emails through an SMTP server or the Microsoft Graph API.

For SMTP delivery, configure the address or fully qualified domain name of the SMTP server.
Graph accepts a message for processing before delivery is complete; a successful test confirms submission, not receipt.

..  note::

    For Microsoft Graph delivery, keep the combined size of all attachments below 2 MB.
    Large message bodies leave less room for attachments.
    Use SMTP delivery for larger messages or attachments.


Microsoft Graph permissions
---------------------------

To send email through Microsoft Graph, register SFTPPlus as an application in Microsoft Entra ID.
The registration and credential setup are similar to those for an :doc:`Exchange Online location </operation-client/exchange-online>`.
The email client requires application-level `Mail.Send` authorization for the Microsoft Graph `sendMail` operation, whether it authenticates with a client secret or workload identity.
An Exchange Online location that reads mail uses a different permission; configure `Mail.Send` for this email client.
The `email_from_address` must identify a mailbox that the application is permitted to send from.

Grant `Mail.Send` using one of these methods:

* For access to all mailboxes in the tenant, grant the Microsoft Graph `Mail.Send` **application permission** in the Entra ID app registration and grant administrator consent.
* To limit sending to selected mailboxes, assign the Exchange Online `Application Mail.Send` role to the application's service principal with a mailbox scope, as described below.

An unscoped Entra ID `Mail.Send` application grant lets the application send as any user in the tenant.
Exchange Online RBAC for Applications and Entra ID grants are additive.
If using scoped RBAC, remove any unscoped Entra ID `Mail.Send` grant; otherwise that grant bypasses the mailbox scope.
For a new scoped setup, use `RBAC for Applications <https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac>`_ rather than `legacy Application Access Policies <https://learn.microsoft.com/en-us/exchange/permissions-exo/application-access-policies>`_.


Restricting sending to a mailbox
--------------------------------

Mailbox restrictions are configured in Exchange Online, not in the Entra ID app registration screen.
The scope and role assignment shown here require an Exchange Online PowerShell connection; the Entra ID portal alone cannot complete this configuration.

#. Create a mail-enabled security group in Exchange Online and add only the mailbox that SFTPPlus may send from.
   For more allowed mailboxes, add them as direct members of the group.
   Nested group members are not included in an RBAC `MemberOfGroup` scope.
#. Connect to Exchange Online PowerShell and check whether an Exchange service principal pointer to the Entra ID application already exists.
   Create it only if needed; an Exchange Online location may already use the same pointer.
   Use the application (client) ID and the **Object ID** shown on the SFTPPlus application's **Enterprise applications** page in Microsoft Entra ID.
   This Object ID identifies the Enterprise application service principal; it differs from the Object ID on the **App registrations** page.
#. Create a management scope for the group's distinguished name and assign the `Application Mail.Send` role within that scope.
#. Remove any Entra ID `Mail.Send` application permission granted to the same app, then test an allowed mailbox and a mailbox outside the scope.

Install the `Exchange Online PowerShell module <https://learn.microsoft.com/powershell/exchange/exchange-online-powershell-v2#install-and-update-the-exchange-online-powershell-module>`_ in PowerShell before connecting:

..  code-block:: powershell

    Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser

For example, after creating the group and registering the application, replace the placeholders and run:

..  code-block:: powershell

    Connect-ExchangeOnline
    $applicationId = "<application-client-id>"
    $servicePrincipalId = "<enterprise-application-object-id>"
    $groupDn = (Get-Group -Identity "sftpplus-senders@example.com").DistinguishedName

Check for an existing Exchange service principal using the Enterprise application Object ID:

..  code-block:: powershell

    Get-ServicePrincipal -Identity $servicePrincipalId

If no matching service principal exists, create it once.
Skip this command when the application was already set up for an Exchange Online location; creating a duplicate fails because the application ID is already in use.

..  code-block:: powershell

    New-ServicePrincipal -AppId $applicationId -ObjectId $servicePrincipalId -DisplayName "SFTPPlus email"

Then create the mailbox scope and role assignment:

..  code-block:: powershell

    New-ManagementScope -Name "SFTPPlus Mail.Send scope" -RecipientRestrictionFilter "MemberOfGroup -eq '$groupDn'"
    New-ManagementRoleAssignment -App $servicePrincipalId -Role "Application Mail.Send" -CustomResourceScope "SFTPPlus Mail.Send scope"

The `Test-ServicePrincipalAuthorization` command validates the Exchange Online role assignment against a specific mailbox.
For the `Application Mail.Send` role, check that `InScope` is `True` for the allowed mailbox and `False` for the mailbox outside the scope.
It does not include separate Entra ID permission grants, so remove any unscoped `Mail.Send` grant before relying on the scope.

..  code-block:: powershell

    Test-ServicePrincipalAuthorization -Identity $servicePrincipalId -Resource "allowed@example.com"
    Test-ServicePrincipalAuthorization -Identity $servicePrincipalId -Resource "outside@example.com"

After the permission changes take effect, a Graph `sendMail` request for a mailbox outside the scope is denied.
See `Microsoft's RBAC for Applications guide <https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac>`_ for the current PowerShell commands and propagation details.


delivery_type
-------------

:Default value: `smtp`
:Optional: Yes
:Values: * `smtp`
         * `microsoft-graph`
:From version: 6.3.0
:Description:
    Choose SMTP delivery or the Microsoft Graph API.
    Existing email clients continue to use SMTP.


authentication_method
---------------------

:Default value: `entra-id`
:Optional: Yes
:Values: * `entra-id`
         * `workload-identity`
:From version: 6.3.0
:Description:
    Select the credential used when `delivery_type = microsoft-graph`.
    Use `entra-id` with `directory_id`, `application_id`, and `password`.
    Use `workload-identity` with the Azure identity environment variables and a projected token file.
    See :ref:`Azure Workload Identity <azure-workload-identity>` for setup requirements.


directory_id
------------

:Default value: Empty
:Optional: Yes
:Values: * Entra ID tenant ID
:From version: 6.3.0
:Description:
    Tenant ID for `microsoft-graph` delivery with `authentication_method = entra-id`.
    With workload identity, this value is ignored; the tenant ID comes from `AZURE_TENANT_ID`.


application_id
--------------

:Default value: Empty
:Optional: Yes
:Values: * Entra ID application ID
:From version: 6.3.0
:Description:
    Application ID for `microsoft-graph` delivery with `authentication_method = entra-id`.
    With workload identity, this value is ignored; the client ID comes from `AZURE_CLIENT_ID`.


proxy
-----

:Default value: Empty
:Optional: Yes
:Values: * `connect://HOST:PORT`
         * `disabled`
:From version: 6.3.0
:Description:
    HTTP CONNECT proxy used for Entra ID and Microsoft Graph requests.
    Leave empty to use the server-wide proxy, or set `disabled` to connect directly.
    Ignored for SMTP delivery.


address
-------

:Default value: `127.0.0.1`
:Optional: Yes
:From version: 3.4.0
:Values: * An IP address or a host name.
:Description:
    This option specifies the IP address or the host name of the
    remote SMTP server.
    Ignored for `microsoft-graph` delivery.


port
----

:Default value: `25`
:Optional: Yes
:From version: 3.4.0
:Values: * A port number for the server.
:Description:
    This option specifies the IP port of the remote SMTP server.
    Ignored for `microsoft-graph` delivery.


username
--------

:Optional: Yes
:Default value: ''
:Values: * text
         * empty
:From version: 3.4.0
:Description:
    Username used to connect to the server.

    Leave it empty to disable SMTP authentication.
    Ignored for `microsoft-graph` delivery.


password
--------

:Optional: Yes
:Default value: ''
:Values: * Plain text password.
:From version: 3.4.0
:Description:
    Password used to connect to the server.

    For SMTP, ignored when no username is defined.
    For `microsoft-graph` with `authentication_method = entra-id`, this is the Entra ID application client secret.
    Ignored with `authentication_method = workload-identity`.


email_from_address
------------------

:Default value: `SFTPPlus <no-reply@sftpplus.example.com>`
:Optional: No
:Values: * email.address@example.com
         * Some Name <email.address@example.com>
         * "Name, Some" <email.address@example.com>
:From version: 3.4.0
:Description:
    Email address used in the `From` field of messages sent from this server.

    You can specify just an email address or a name and email address.
    With `microsoft-graph` delivery, SFTPPlus sends both values to Microsoft Graph and uses the address to select the sending mailbox.
    Exchange Online may display the mailbox's configured name instead of the name supplied here.
    The `From` address must be a valid Entra ID email address for an existing user or shared mailbox in the Microsoft 365 tenant, and the mailbox must be within the application's `Mail.Send` scope.
    Microsoft Graph identifies the sending mailbox using this address in the `/users/{id-or-upn}/sendMail` request, so it must resolve as that mailbox's user principal name; an SMTP alias that differs from the user principal name may fail.
    An arbitrary external or non-existent sender address cannot be used.
    An unauthorized sender may result in `ErrorSendAsDenied`; an unknown mailbox can produce a different error.

    ..  note::
        For SMTP delivery, use a real email address so that delivery errors can be returned to it.


email_to_recipients
-------------------

:Default value: Empty
:Optional: Yes
:Values: * email.address@example.com
         * Some Name <email.address@example.com>
         * "Last, First" <email.address@example.com>
:From version: 4.1.0
:Description:
    Email address or addresses used as the default recipients for email
    sent by SFTPPlus.
    Each recipient can include a display name.
    Configure each recipient on a separate line.
    Display names retain their case; quote a name that contains a comma, as in the `Last, First` example above.

    This value is used when no explicit recipient is defined for an
    event handler or other email sender component.
