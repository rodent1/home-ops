# UniFi Network MCP

Use `https://unifi-mcp.rodent.cc/mcp` over Streamable HTTP on the internal
gateway. Clients send `Authorization: Bearer <token>`. Keep the controller
key on the server.

Create a dedicated `unifi-mcp` item in the 1Password vault used by
`onepassword-connect`. The [ExternalSecret](app/externalsecret.yaml) needs
these fields.

| Field                           | Value                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------ |
| `UNIFI_NETWORK_API_KEY`         | UniFi integration key issued to a dedicated read-only identity                             |
| `UNIFI_NETWORK_SSL_FINGERPRINT` | SHA-256 fingerprint of the controller certificate                                          |
| `UNIFI_MCP_HTTP_AUTH_TOKEN`     | Independent random bearer token, at least 32 printable ASCII characters without whitespace |

Verify the fingerprint against the console before saving it and update it
when the certificate rotates.

```sh
openssl s_client -connect unifi.internal:443 -servername unifi.internal </dev/null 2>/dev/null |
    openssl x509 -noout -fingerprint -sha256
```

The [server](https://github.com/sirkirby/unifi-mcp/tree/network/v0.60.0/apps/network)
uses API-key inventory reads. Session-only tools and the live event feed
are unavailable. Create, update and delete policies are disabled. To verify
the connection, list devices and compare the AP inventory with UniFi.
