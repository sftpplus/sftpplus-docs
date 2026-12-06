HTTP / HTTPS Service
====================



Introduction
------------

This page contains information on the usage and behaviour of the `http` and
`https` file transfer services.

.. _custom-appearance:

See :doc:`Web Client branding </operation/web-client-branding>` to configure custom logos, a favicon, and a stylesheet using the service's `theme_path` option,
including light and dark color palettes for the third-generation Web Client.

The HTTP / HTTPS file transfer service provides a HTML-based interface
designed to work in any web browser,
including older versions of browsers where JavaScript or cookie features are
either not supported or enabled.

The same HTTP/HTTPS file transfer service allows receiving files over the AS2 protocol.
Check the dedicated :doc:`AS2 server usage </operation/as2-server>` to learn more about the SFTPPlus AS2 server.

There is also a REST JSON API and WebDAV API available, designed to allow 3rd party applications to exchange files with SFTPPlus.
Check our :doc:`developer documentation </developer/index>` to learn more about the available APIs.


.. _http-public-url:

Configuring and testing the public URL
--------------------------------------

Set the HTTP or HTTPS service's `base_url` to the public address used to access the service.
SFTPPlus uses this address to build password recovery links.
For example, use `https://files.example.com`.
The URL must identify the service root without credentials, a path prefix, a query, or a fragment.
Use HTTPS to protect recovery links and passwords in transit.

This option is required when password recovery is enabled.
The service cannot start if the URL is missing or invalid.
The recovery URL is resolved at startup; changing this option requires a service restart.
It does not change the service's listening address or its URL paths.

Use the **Test** button next to **Public URL** in the Web Manager to check the address before saving.
Your browser requests the public `__chsps__/constants.js` resource and checks its response without executing the script.
For HTTPS, your browser must trust the public service's certificate.
A Web Manager opened over HTTPS cannot test an HTTP URL because browsers block mixed content.

See :doc:`/configuration-server/http-service` for the `base_url` configuration option.


Recovering a forgotten password
-------------------------------

Web Client gen3 can send a password recovery link to an account's configured email address.
An administrator must enable recovery on both the HTTP or HTTPS service and the account's primary group, configure the service's public URL, and configure the default Email Client resource.
See :doc:`/configuration-auth/password-update` for the requirements and configuration steps.

On the login page, select **Forgot your password?**, enter your email address, and select **Send recovery link**.
The confirmation is the same whether or not the email address belongs to an eligible account.
If an address belongs to more than one account, SFTPPlus does not send a recovery email.
Contact the server support team if you cannot receive a link.

Open the link in the email, enter and confirm a new password, and select **Save new password**.
After the success message, select **Back to login** to sign in with the new password.
Your new password must meet the server's password policy.
The form shows the minimum length, minimum strength, and required character types,
and enables saving when the displayed checks pass.
These requirements are available only after the server validates your recovery link.
Viewing them does not use the link or extend its expiry time.
Existing multifactor authentication requirements remain in effect.

Recovery links expire after 15 minutes and can reset a password only once.
If a password is rejected by the password policy, enter a compliant password and submit the same form again.
The link remains valid until its original expiry time.
For other recovery failures, request a new link using your original email address.
Links are also invalidated when the HTTP or HTTPS service stops or restarts, when the account's password changes, or when the account no longer qualifies for recovery.
SFTPPlus keeps only a hash of each recovery token in memory.

Each accepted recovery request invalidates earlier links for the same account.

Each HTTP service accepts at most ten recovery requests per source IP address in a 10-minute window.
Additional requests receive a generic rate-limit error and do not send email or invalidate existing links.
Unknown email addresses also count towards this limit.
Behind a reverse proxy, recovery uses the same `client_forwarded_header` configuration as authentication.

The service tracks up to 10,000 source IP addresses at a time.
If this capacity is reached, requests from new sources receive the same generic rate-limit error until an existing window expires.
The limit is held in memory and resets when the service restarts.
It limits individual sources; clients using different source IP addresses have separate limits.
Only the link from the latest request can be used.

If you receive a recovery email you did not request, you can ignore it or report the incident to the server administrator.
Recovery requests, email delivery results, and password recovery results are recorded in the activity log.


HTTP protocol compatibility
---------------------------

The HTTP protocol is implemented based on
`RFC 2616 <http://tools.ietf.org/html/rfc2616>`_,
while the HTTPS protocol is based on
`RFC 2818 <http://tools.ietf.org/html/rfc2818>`_.

The Web Manager GUI provides configuration options and status indications
to the state of the `http` or `https` service:

..  image:: /static/operation/http-https-enabled.png

For more details about the configuration options, please go to the dedicated
:doc:`HTTP/HTTPS configuration</configuration-server/http-service>` page.


File management functionality
-----------------------------

..  image:: /static/operation/http-service.png


Above is a screenshot of the HTTP / HTTPS file management functionality.

----

..  image:: /static/operation/http-invalid-folder-structure.png


Above is a screenshot of how errors are communicated - in this case, when an
invalid folder is being created.

----

The HTTP and HTTPS service allows the same level of file access as the other
available file transfer services such as FTPS or SFTP.

When using the file transfer service in a browser without JavaScript or
cookies, some of the advanced features are not available.

Basic features, listed below, are supported:

* Authenticate using HTTP Basic Auth method
* Navigate folders' structure
* Download files
* Create new folders
* Upload files
* Delete files and folders
* Recursive deletion of a folder


Web Client versions
-------------------

Recent SFTPPlus versions provide a newer Web Client that uses capabilities
available in modern browsers.

For legacy purposes or to avoid disrupting existing web UI file transfer
processes,
you can configure the HTTP web client to use an older version of the
user interface::

    [services/9ac4-1054-f0e4]
    name = HTTPS File Transfer Service
    type = http

    ui_version = ui-gen-2

The latest UI version is `ui_version = ui-gen-3`.
Configuration migration changes existing `ui-gen-1` settings to `ui-gen-2`.

..  warning::

    An upload can start through drag and drop before the user clicks or presses a key on the page.
    Web browsers may suppress the confirmation warning when refreshing, closing, or leaving a page that has not received this interaction.
    Drag and drop alone may not satisfy the browser's interaction requirement.
    This is a web browser limitation: the Web Client cannot force the warning to appear.
    Leaving the page cancels unfinished uploads and discards the remaining upload queue, even when no warning is shown.


Folder upload compatibility
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Folder selection uses the browser's directory-handle picker when available, preserving empty directories.
Browsers without this API use a file-only folder picker, which omits empty directories.
To preserve empty directories in those browsers, users must drag and drop the folder into the listing using a browser that supplies directory entries.


Third-generation login
----------------------

With `ui_version = ui-gen-3`, the login page displays a button for each configured OpenID Connect authentication method enabled for the HTTP/HTTPS service.
You can offer multiple Microsoft Entra ID, Google, or Okta methods on the same login page.
Each button displays the authentication method's configured name and an icon identifying the provider.

Configure the service's `authentications` option to select its authentication methods.
When this option is empty, the service uses the server's authentication methods.
Stopped or failed methods remain visible on the login page.
Restart the HTTP/HTTPS service after changing its authentication methods or the inherited server list.
The provider configuration and callback URLs are the same as for the second-generation Web Client.

Password authentication methods share a username and password form.
When there is only one password authentication method, its name appears above the form.
The separate two-factor authentication code field is available when application authentication is enabled.
If only OpenID Connect methods are available, the password form is hidden.


Custom service information link
-------------------------------

You can configure the login page to show a custom link which opens a message box with more info when pressed.

This is done using the `login_footnotes` configuration option.
This configuration option is defined on multiple lines.

To define a link with the text `Terms of Service`
that opens a message box titled `ACME Company Terms of Service`
containing your terms of services,
use a configuration similar to this example::

    [services/9ac4-1054-f0e4]
    name = HTTPS File Transfer Service
    type = https

    login_footnotes = Terms of Service
        ACME Company Terms of Service

        Posted: 21 March 2024
        Effective: 1 June 2024

        Thank you for using our product!

        These Terms of Service cover your use of the ACME Company services.
        When you use our services, you provide us your files and their content.

        These terms don't give us any rights to your content, except for the limited rights that enable us to offer these services.


Custom trigger buttons
----------------------

Using the `triggers` configuration of the HTTP and HTTPS file transfer service,
you can define one or multiple custom actions for the Web Client.
The second-generation Web Client displays them as buttons.
The third-generation Web Client lists them in the `Actions` menu when the
account has selected one or more files or folders and its group membership
permits them.

When defining the action name for a trigger, avoid the built-in form actions
`delete-members`, `download-members`, `create-folder`, and `upload-file`.
These names conflict with existing file operations.

When an account invokes a trigger for selected files or folders,
the service emits event 40043 with the trigger name and the selected items'
server paths.
Configure an event handler for that event to perform the intended action.
The trigger alone does not change the selected items.

The following types are available:
    * `primary` (dark blue)
    * `info` (light blue)
    * `success` (green)
    * `warning` (amber)
    * `danger` (dark red)
    * `inverse` (black)

The buttons can be displayed for all users, or only for the members of a
specific group.

When no group configuration is defined, the button is displayed for members
of all groups.

If you want a button to be visible to members of multiple groups, create a
separate trigger definition for each group.

Below is an example of four buttons which will be displayed under the following
conditions.

`Approve` is a green button available only to members of the supervisor group.

`Reject` is an amber button available to members of the supervisor group and
the users group.

`Cancel` is a light-blue button available only to members of the users group.

`Raise incident` is a dark red button displayed for any user.

    [services/9ac4-1054-f0e4]
    name = HTTPS File Transfer Service
    type = http

    triggers:
      Approve, success, SUPERVISORS_GROUPS_UUID
      Reject, warning, SUPERVISORS_GROUPS_UUID
      Reject, warning, USERS_GROUPS_UUID
      Cancel, info, USERS_GROUPS_UUID
      Raise incident, danger

..  figure:: /static/operation/http-service-custom-actions-light.png
    :alt: Actions menu with configured custom triggers in the Web Client.
    :figclass: light-only

    Custom triggers in the Web Client Actions menu.

..  figure:: /static/operation/http-service-custom-actions-dark.png
    :alt: Actions menu with configured custom triggers in the Web Client.
    :figclass: dark-only

    Custom triggers in the Web Client Actions menu.


Load balancer
-------------

The HTTP/HTTPS services of SFTPPlus can be integrated in a
load balancing solution.

Installations using the same service configuration intentionally use the same session cookie name, even when they listen on different ports.
They represent one logical service behind a load balancer.
Browsers do not separate cookies by port, so direct access to both installations on the same hostname does not provide independent sessions.
Use different service UUIDs if the installations need independent sessions.
Each installation keeps its sessions in its own memory, so the load balancer must send a client's requests to the installation that created the session.
A shared cookie name alone does not let a session move between installations.

SFTPPlus requires no extra configuration
when functioning behind a layer 4 TCP balancer or DNS load balancer.

AWS Network Load Balancer and Azure Load Balancer are examples of layer 4
load balancers.

For Layer 4 load balancers,
make sure the forwarded traffic has a persistent session based on the
client's source IP address.

When using a layer 7 HTTP/HTTPS load balancer, you will need to adjust
Cross-Site Request Forgery (CSRF) protection.
This is because the HTTP load balancer is not updating some of the headers
found in the initial request when forwarding a request
to the load balanced node.
This result in a request that appears to be coming from a different site.

AWS Application Load Balancer and Azure Application Gateway are examples of
Layer 7 load balancers.

For HTTP / Layer 7 load balancers,
enable session affinity (sticky sessions) so a browser session stays on the installation that created it.
For cookie-based affinity, a load balancer may set its own routing cookie, separate from the SFTPPlus session cookie `SESSION-<percent-encoded service UUID>`.
There is no standard name for the load balancer's affinity cookie; use the name and configuration documented for your load balancer.
If the load balancer supports affinity based on an application cookie, configure it with the exact SFTPPlus session cookie name for the service.

When the HTTP/HTTP file transfer service is not configured for the
load balancer, you will see `400 Possible CSRF` errors.

When the load balancer is configured with the listeners
``https://files.example.com`` on default port 443 and
``https://www.example.com`` on port 10443, and it
forwards all requests to SFTPPlus at ``http://worker1.example.com``,
you will need to configure SFTPPlus as follows::

    [services/9ac4-1054-f0e4]
    name = HTTPS File Transfer Service
    type = http
    address = worker1.example.com
    port = 18080

    accepted_origins = files.example.com, www.example.com:10443

If you have an HTTP (unsecure) load balancer that is accesses by the users as
``http://files.example.com`` and it forwards all requests to SFTPPlus at ``http://worker1.example.com``,
you will need to configure SFTPPlus as follows,
adding `http` as the first value for `accepted_origins`::

    [services/9ac4-1054-f0e4]
    name = HTTPS File Transfer Service
    type = http
    address = worker1.example.com
    port = 18080

    accepted_origins = http, files.example.com


Public site
-----------

SFTPPlus can serve as a public file transfer server.
Visitors can access files on the server without prior authentication.

To enable public access, you need to explicitly define an application account
to be used for handling the files via the public interface.

The account will define the path from where the public files are served and
the permissions used for each file.

The public site is not limited to read-only access.
Visitors of the public site will have the same access as defined in the
public account configuration.

The public file access is recorded in the audit log under the
configured account.
It is recommended to set up a dedicated account for the public access and
not to reuse an existing account.

Below is an example for a general download-only public root access,
which will deny downloading any ``.exe.`` file and
allow uploading files inside the ``/reports/`` folder.

The public files will be available at the
following URL: `https://example.tld/public-access`.

In this example, public access will no longer be available after the
23rd of March 2025, when the public account is set to expire.::

    [services/9ac4-1054-f0e4]
    name = HTTPS File Transfer Service
    type = https

    public_account_uuid = 92ad5b32-d8d7-4ed8-94e1-dbb9f01383f4
    public_name = public-access

    [accounts/92ad5b32-d8d7-4ed8-94e1-dbb9f01383f4]
    name = public-http
    type = application
    description = Files available without password over HTTP.
    group = 95373161-b944-4d70-af5e-cab1976cc535

    home_folder_path = /local/path/to/public/files
    default_permissions = allow-read, allow-list
    path_permissions =
        *.exe, deny-full-control
        /reports/, allow-write

    expire_datetime: 2025-03-23

    [groups/95373161-b944-4d70-af5e-cab1976cc535]
    name = http-group
    virtual_folders: /shared, /ftp-files/shared

The `create_home_folder` and `home_folder_structure` account and group
configurations are ignored for the public HTTP access.


Hidden parent directories
-------------------------

You can configure the HTTP access to serve files from a folder which is not directly visible via the normal file browser interface.

Assuming that the following user is configured as either the account for public access,
or is a user authenticated with valid credentials::

    [accounts/hidden-upload-uuid]
    enabled: Yes
    name: hidden-upload
    home_folder_path: /srv/upload_files
    description: Account user for HTTP public access

    default_permissions: allow-list, allow-read
    path_permissions:
        /uploads, deny-full-control
        /uploads/*/*, allow-list, allow-write, allow-read

The user will have read-only access to all of the files from the `/srv/upload_files` folder.
It will also see that there is an `uploads` folder, but it will not be able to access it or any of its content.

If a sub-folder like `/srv/upload_files/uploads/bb6b9102350b` exists,
the user will be able to access it by providing the `/home/uploads/bb6b9102350b` URL.
It can upload or download files from that directory.
In this case the `bb6b9102350b` value acts as a private access token.


Authentication process
----------------------

The HTTP file transfer service will use a single cookie to manage the
authentication process.

A single session cookie is used for all the file transfer operations.

The session cookie is set with `httpOnly` and `sameSite` options.
For the HTTPS service, cookies are set with the `secure` option.

For simple usage via the command line with tools like as cURL or Wget,
HTTP Basic Auth is available.

..  warning::
    HTTP Basic Auth will send credentials in a plain text encoding and it is
    not recommended to use HTTP Basic Auth over unsecured HTTP connections.


Usage without cookies
---------------------

While we recommend using the HTTP file transfer server from a browser which allows cookies,
SFTPPlus can be used without cookies.

SFTPPlus uses cookies only for functional reasons, with a security cookie use to check the authentication state of an user, or to know when to deliver an error message.

No personal identifiable information is tracker or gathered by SFTPPlus.

The lack of availability of HTTP cookies will not affect the HTTP service
server-side functionalities.

To trigger the authentication process you will need to access the file
transfer service using the following URL::

    https://SERVER:PORT/home/?without-cookies

When HTTP cookies are not available,
the authentication in a web browser is done via HTTP Basic Auth.
The logout functionality is not available without cookies.


..  warning::
    HTTP Basic Auth will send credentials in a plain text encoding and it is
    not recommended to use HTTP Basic Auth over unsecured HTTP connections.


HTTP/1.1 100 Continue status code
---------------------------------

HTTP/HTTPS file transfer service can handle HTTP/1.1 client requests
made using the 100 (Continue) status.
This allows the client sending the request message with a given
request body to determine whether the origin server is willing to accept the
request (based on the request headers) before the client sends the request
body.

For example, it might be inappropriate or highly inefficient for the client to
send a large body if the server rejects it solely based on the body size.


Account and password expiration warnings
-----------------------------------------

The Web Client warns you when your password or account is due to expire within
the intervals configured by the `password_expiration_warning` and
`account_expiration_warning` options on the analytics resource. If either
option is disabled, the Web Client uses a two-week warning interval for that
expiry type.
Password warnings link to the Security page when you can change your password.
Otherwise, they ask you to contact your administrator.
Account warnings always ask you to contact your administrator and can be
dismissed for the current login session. Dismissing an account warning hides it
across page navigation and reloads; it appears again after the next login.
These warnings use the account settings maintained by SFTPPlus; expiration dates managed by an external identity provider are not available.

Administrators can set the HTTP service's `frontdesk_link` option to an email address or support website.
This adds a contact link to warnings that require administrator help.
