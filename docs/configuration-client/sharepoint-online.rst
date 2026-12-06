SharePoint Online Sites
=======================



Introduction
------------

This page covers the SFTPPlus configuration options for connecting to a SharePoint Online site.

A `sharepoint-online` location provides access to a SharePoint Online site hosted in Azure cloud.

Check the separate documentation :doc:`page for implementing SharePoint Online transfers</operation-client/sharepoint-online>` to find out more about how to integrate SFTPPlus with SharePoint Online sites.

..  note::
    For on-premise SharePoint sites,
    see the :doc:`webdav location transfers</configuration-client/webdav>`.

In order for SFTPPlus to be able to connect to SharePoint Online,
SFTPPlus needs to be registered as an application on Entra ID and given read and write permissions to the specific SharePoint site.

Check the :doc:`registering SFTPPlus application for SharePoint Online </operation-client/sharepoint-online>` documentation, to find out more about how to configure Entra ID and SharePoint Online.


.. include:: /configuration-client/locations-commons.include.rst


url
---

:Default value: Empty
:Optional: No
:From version: 5.16.0
:Values: * URL
:Description:
    Base URL of your SharePoint Online site.

    This can be the root site, like `url = https://sftpplus.sharepoint.com`
    or it can be a sub-site like `url = https://sftpplus.sharepoint.com/sites/test-site`.


authentication_method
---------------------

:Default value: `entra-id`
:Optional: Yes
:Values: * `entra-id`
         * `workload-identity`
:From version: 6.3.0
:Description:
    Select how SFTPPlus authenticates with Microsoft Graph and SharePoint Online.
    Use `entra-id` with the configured client secret, directory ID, and application ID.
    Use `workload-identity` with a projected service account token and the Azure identity environment variables.
    See :ref:`Azure Workload Identity <azure-workload-identity>` for setup requirements.


password
--------

:Default value: Empty
:Optional: Yes
:From version: 5.16.0
:Values: * OAuth2 client secret
:Description:
    This option specifies the OAuth2 client secret used to authenticate on the remote server.
    The client secret is created from the Entra ID portal, using the App Registration page.
    Ignored when `authentication_method = workload-identity`.


directory_id
------------

:Default value: Empty
:Optional: Yes
:Values: * Text
:From version: 5.16.0
:Description:
    Directory (tenant) ID of the SFTPPlus inside the Entra ID.
    This value can be viewed after registering SFTPPlus in Entra ID via the `App registrations` page.
    With workload identity, this value is ignored; the tenant ID comes from `AZURE_TENANT_ID`.


application_id
--------------

:Default value: Empty
:Optional: Yes
:Values: * Text
:From version: 5.16.0
:Description:
    Application (client) ID of the SFTPPlus inside the Entra ID.
    This value is obtained after registering SFTPPlus in Entra ID via the `App registrations` page.
    With workload identity, this value is ignored; the client ID comes from `AZURE_CLIENT_ID`.


tls_trusted_certificates
------------------------

:Default value: Empty
:Optional: Yes
:Values: * Empty
         * UUID of a trusted-certificates vault item.
:From version: 5.26.0
:Description:
    Defines additional certificate authorities trusted for outgoing Microsoft Graph and SharePoint Online HTTPS connections.

    The Microsoft certificate authorities distributed with SFTPPlus are always trusted.
    Leave this empty when no additional certificate authority is required.
