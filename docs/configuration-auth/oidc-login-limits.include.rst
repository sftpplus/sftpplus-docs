Each authentication method allows up to 32 pending sign-ins per source IP address and 1024 in total.
Users sharing a public IP address share the per-IP limit.
If a limit is reached, finish a pending sign-in or wait up to two minutes before trying again.

Restarting the authentication method clears all pending sign-ins and restores the available capacity.
Users with pending sign-ins must start the sign-in process again.
Existing authenticated sessions are unaffected.

When using a reverse proxy, configure `client_forwarded_header` on the HTTP service or Web Manager to identify the original client IP address.
Otherwise, all users behind that proxy share its IP address and pending sign-in limit.
The proxy must replace client-supplied forwarding headers with trusted values, and clients must not be able to bypass the proxy.
