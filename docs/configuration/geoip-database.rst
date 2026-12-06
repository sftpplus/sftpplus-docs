IP geolocation database
=======================

SFTPPlus uses a bundled database to identify the estimated country and autonomous system (AS) associated with public IPv4 and IPv6 addresses.
The Web Manager displays this information in newly recorded activity log events,
successful login reports, application account and administrator login records, and security policy blocked IP lists.
Event handlers can access it through `account.peer.country_code`, `account.peer.asn_number`, and `account.peer.asn_name`.
Private addresses and addresses without matching information have empty values.
IP geolocation is an estimate and does not identify a person's location.

Lookups run locally and do not send IP addresses to an external service.
IP address data is powered by `IPinfo <https://ipinfo.io>`_.
The database is derived from `IPinfo Lite <https://ipinfo.io/developers/ipinfo-lite-database>`_
and distributed under the `Creative Commons Attribution-ShareAlike 4.0 International licence <https://creativecommons.org/licenses/by-sa/4.0/>`_.
SFTPPlus extracts the country and ASN data and converts it to its local database format.
This licence applies to the IP geolocation database.
The bundled database is updated with each new SFTPPlus release.

Country names are reviewed whenever the bundled database is updated for a release.
If an upstream update introduces a country code without a name, release preparation fails until that name is added.
Release preparation also fails if the name list includes a code absent from the refreshed bundled database.

Existing activity log entries retain their recorded information.
Login reports and blocked IP lists resolve GeoIP details from the currently loaded database when requested.
Updating the loaded database therefore changes the geographic information displayed for existing login records and bans.
Updating the database can change country assignments and the country codes or ASNs available to access rules.
Existing databases remain supported in version 1 format.
An existing custom database remains selected until it is updated or removed.

Country and ASN access rules
----------------------------

The `source_ip_filter` option also accepts two-letter country codes and autonomous system numbers (ASNs).
Use the `ASN` prefix for an autonomous system number.
Country codes and ASN rules are case insensitive.
The values must be present in the GeoIP database loaded by SFTPPlus.
An unknown country code or ASN is rejected as invalid configuration.
See :doc:`the bundled country code and name guide <geoip-country-codes>` for the codes in this release.
An updated custom database can have a different set of codes and ASNs.
For example::

    source_ip_filter =
      allow DE
      allow es
      allow ASN1234
      deny RO
      deny ASN8324

Rules are evaluated from top to bottom, and the first match determines the action.
Country and ASN rules can be mixed with IP addresses and CIDR ranges.
An address without a country or ASN in the database does not match a country or ASN rule.
See :doc:`authentication rules </configuration-auth/authentication>` for account and group behavior, and :doc:`security policies </configuration-auth/security-policy>` for service-level behavior.

Updating and inspecting the database
------------------------------------

To download and validate the latest database,
set the `IPINFO_TOKEN` environment variable to your IPinfo access token,
available from your `IPinfo account dashboard <https://ipinfo.io/dashboard>`_.
Run the command for your platform:

.. tab-set::

   .. tab-item:: Linux/macOS

      .. code-block:: text

         export IPINFO_TOKEN='your-ipinfo-token'
         bin/admin-commands.sh geoip-update

   .. tab-item:: Windows

      .. code-block:: text

         set "IPINFO_TOKEN=your-ipinfo-token"
         admin-commands.bat geoip-update

The command reports when the update starts and shows download, validation, and publication progress.
The command saves the database as `run/geoip_lite.db` in the SFTPPlus installation directory.
If that path already contains a file, the command backs it up as `run/geoip_lite.db.bak` before downloading and reports the backup path.
This overwrites any earlier backup at that path, and the temporary backup is removed after a successful update.

Download or validation failures leave the existing database and backup in place.
If publication fails, the command restores the existing database from the backup.
If `run/geoip_lite.db` is a directory, the command fails before downloading any data.

The bundled database is unchanged.
The update is published only after the downloaded file and the resulting database have been validated.

Restart SFTPPlus to use the updated database.

..  note::

    At startup, SFTPPlus uses `run/geoip_lite.db` when that file exists.
    If this custom file cannot be loaded, startup fails rather than falling back to the bundled database.
    Remove or replace the invalid file before starting SFTPPlus again.
    Without a custom file, SFTPPlus uses the bundled database; startup also fails if the bundled database cannot be loaded.

To inspect the database selected by the same rule, run:

.. tab-set::

   .. tab-item:: Linux/macOS

      .. code-block:: text

         bin/admin-commands.sh geoip-search 8.8.8.8

   .. tab-item:: Windows

      .. code-block:: text

         admin-commands.bat geoip-search 8.8.8.8

The result shows the country and ASN, their names where available, and each matching IP range.
For example, the output can look like this:

.. code-block:: text

    IP: 8.8.8.8
    Country: US
    Country name: United States
    Country range: 8.6.22.0 - 8.10.5.255
    ASN: ASN15169
    ASN name: Google LLC
    ASN range: 8.8.8.0 - 8.8.8.255

The country and ASN ranges can differ.
An address without a matching entry is reported as `Unknown`.

If a custom database contains a code without a bundled country name, the country name is reported as `Unknown`.
The custom database update still succeeds, and the code can be used in a `source_ip_filter` rule when it is present in that database.
