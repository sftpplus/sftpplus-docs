Server guides
=============

The instructions found in this section are targeted at system administrators or
application developers looking to use SFTPPlus' server-side capabilities
based on the available configuration and without the need to implement
custom components.

If you are looking to implement bespoken functionality, see the
:doc:`Developers documentation
</developer/index>`.

.. grid:: 1 1 2 1
    :gutter: 2
    :padding: 0
    :class-container: surface

    .. grid-item-card:: :octicon:`sliders` FTP/FTPS usage
        :link-type: doc
        :link: ./ftp

        Here you will find information about the server-side usage and behaviour
        of the FTP commands implemented by the FTP service/server.

    .. grid-item-card:: :octicon:`sliders` SFTP / SCP usage
        :link-type: doc
        :link: ./sftp

        This section contains information about using the SFTP / SCP
        file transfer service.

    .. grid-item-card:: :octicon:`paper-airplane` HTTP / HTTPS server
        :link-type: doc
        :link: ./http

        This section contains information on the usage and behaviour
        of the HTTP and HTTPS file transfer services.

    .. grid-item-card:: :octicon:`paper-airplane` AS2 server
        :link-type: doc
        :link: ./as2-server

        Learn how to configure and operate the AS2 server in order to
        receive files.
        AS2 is supported over HTTP or HTTPS servers.

    .. grid-item-card:: :octicon:`sliders` Web Client branding
        :link-type: doc
        :link: ./web-client-branding

        Configure custom logos and color palettes for the Web Client's light and dark themes.

    .. grid-item-card:: :octicon:`shield-lock` Server-side TLS configuration
        :link-type: doc
        :link: ./server-side-tls

        In this section you will find more details about the TLS and mutual TLS
        server-side configuration options available in SFTPPlus.
        This includes information about configuring certificates,
        TLS versions, mutual TLS, and cipher suites, for protocols such as FTPS or HTTPS.

    .. grid-item-card:: :octicon:`sliders` Let's Encrypt Certificate Automation
        :link-type: doc
        :link: ./lets-encrypt

        Learn how to automate SSL certificate issuance and renewal using Let's Encrypt,
        including configuration steps and integration with SFTPPlus services.

    .. grid-item-card:: :octicon:`sliders` File system access
        :link-type: doc
        :link: ./filesystem-access

        Learn how SFTPPlus handles native file system access on both Unix-like and Windows platforms for the server-side operations.


..  toctree::
    :maxdepth: 1
    :hidden:

    ftp
    sftp
    http
    web-client-branding
    as2-server
    server-side-tls
    lets-encrypt
    filesystem-access
