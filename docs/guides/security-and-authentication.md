# Security And Authentication

Kommander nodes send Raft messages to each other, for example votes and log entries. Transport security makes sure that only members of your cluster can send these messages to a node, and that the traffic uses TLS.

Authentication is off by default (`NodeAuthenticationMode = Disabled`). A node then doesn't check the sender of a node-to-node request. This is acceptable for local development and in-memory tests. For a production cluster on a network, turn on authentication before the cluster carries real data.

The settings apply to the node-to-node REST traffic and gRPC traffic. You configure them through `RaftConfiguration.TransportSecurity`. This page describes the authentication modes and the TLS rules. It also shows how to configure mutual TLS, which gives each node a separate transport identity. For a quick choice, see [Recommended Setups](#recommended-setups).

## The Primary Configuration Object

`RaftTransportSecurityOptions` contains the security settings of the network transport.

```csharp
RaftConfiguration configuration = new()
{
    Host = "node-a",
    Port = 2070,
    TransportSecurity = new()
    {
        NodeAuthenticationMode = RaftNodeAuthenticationMode.SharedSecret,
        SharedSecret = "replace-with-a-real-cluster-secret",
        RequireTls = true
    }
};
```

`RaftTransportSecurityOptions` has eleven primary fields.

- `NodeAuthenticationMode`
- `SharedSecret`
- `HeaderName`
- `RequireTls`
- `AllowInsecureCertificateValidation`
- `AllowedClockSkew`
- `TrustedServerCertificateThumbprints`
- `TrustedClientCertificateThumbprints`
- `ClientCertificatePath`
- `ClientCertificatePassword`
- `ClientCertificate`

## Authentication Modes

Kommander has three authentication modes, and each mode has a section below.

### Disabled

`Disabled` means that Kommander does not enforce transport authentication.

That mode is convenient for local development and in-memory tests. It is not correct for production network traffic.

### SharedSecret

`SharedSecret` signs the node-to-node requests with a cluster secret, and the receiver validates each one. See [What Shared-Secret Authentication Checks](#what-shared-secret-authentication-checks).

This mode authenticates the membership in the cluster. It does not authenticate a specific node identity. Each node with the shared secret can sign as a cluster member. Therefore, rotate the secret as a credential of the full cluster.

### MutualTls

`MutualTls` authenticates the peers during the TLS handshake.

In this mode, both sides of the connection present and check certificates.

- The client presents a node certificate with a private key.
- The server validates the client certificate.
- The client validates the server certificate.
- No shared-secret signature goes with each request.

Use mutual TLS when you need a credential for each node. Also use it for certificate rotation by node. It gives stronger protection after the compromise of one node credential.

```csharp
RaftConfiguration configuration = new()
{
    Host = "node-a",
    Port = 2070,
    TransportSecurity = new()
    {
        NodeAuthenticationMode = RaftNodeAuthenticationMode.MutualTls,
        ClientCertificatePath = "/etc/kommander/node-a.pfx",
        ClientCertificatePassword = Environment.GetEnvironmentVariable("NODE_CERT_PASSWORD"),
        TrustedClientCertificateThumbprints =
        [
            "5E9B...",
            "A31C...",
            "7F02..."
        ],
        TrustedServerCertificateThumbprints =
        [
            "5E9B...",
            "A31C...",
            "7F02..."
        ]
    }
};
```

An embedded host that already loaded an `X509Certificate2` can set `ClientCertificate` directly. That field has precedence over `ClientCertificatePath`.

With the server executable, `--client-certificate` points to the PKCS#12 certificate for the peers. In `MutualTls` mode, the server presents `--https-certificate` if you omit that flag.

Kommander loads the client certificate one time. It then caches it for the life of the process. To rotate a certificate, add the new thumbprint to the trust lists of all nodes. Then restart each node with the new certificate.

An embedded host must also make Kestrel ask for a client certificate during the TLS handshake. Otherwise, peer calls fail with `CertificateRequired`. The server executable does this for you. `AllowCertificate` does not work here. It needs TLS renegotiation, and HTTP/2 forbids renegotiation.

```csharp
builder.WebHost.ConfigureKestrel(kestrel =>
{
    kestrel.ListenAnyIP(2070, listen =>
    {
        listen.Protocols = HttpProtocols.Http1AndHttp2;
        listen.UseHttps(certificatePath, certificatePassword, https =>
        {
            https.ClientCertificateMode = ClientCertificateMode.RequireCertificate;

            // Kommander checks TrustedClientCertificateThumbprints after the handshake.
            https.ClientCertificateValidation = (_, _, _) => true;
        });
    });
});
```

All callers on that port must then present a certificate. For this reason, keep public API traffic on another port.

## Legacy Bearer Token Compatibility

`RaftConfiguration` has a legacy compatibility setting, `HttpAuthBearerToken`.

Internally, `GetEffectiveTransportSecurity()` uses `HttpAuthBearerToken` when all three of these conditions are true.

- `TransportSecurity.SharedSecret` is empty.
- `HttpAuthBearerToken` has a value.
- `NodeAuthenticationMode` is not `MutualTls`.

That fallback lets the older REST-based configurations work. A new configuration must use `TransportSecurity.SharedSecret`.

## What Shared-Secret Authentication Checks

For an authenticated network request, Kommander signs and validates six fields.

- the HTTP method or the gRPC method
- the request path or the RPC name
- the sender node
- the timestamp
- the nonce, a value that the sender uses for one request only
- the request body.

These checks stop an unsigned or forged request, and a replay, where an attacker captures a valid request and sends it again.

`RaftTransportAuthenticator` does the checks in the order of the diagram, and it stops at the first failure.

```mermaid
flowchart TD
    req(["Signed request"]) --> tls{"TLS present, or RequireTls off?"}
    tls -->|No| e1["TlsRequired"]
    tls -->|Yes| fields{"Signature, sender, timestamp, and nonce present?"}
    fields -->|No| e2["MissingFields"]
    fields -->|Yes| parse{"Fields well formed?"}
    parse -->|No| e3["MalformedFields"]
    parse -->|Yes| skew{"Timestamp within AllowedClockSkew?"}
    skew -->|No| e4["TimestampSkewExceeded"]
    skew -->|Yes| sig{"Signature matches?"}
    sig -->|No| e5["InvalidSignature"]
    sig -->|Yes| nonce{"Nonce not seen before?"}
    nonce -->|No| e6["ReplayDetected"]
    nonce -->|Yes| ok(["Success"]):::leader
```

For REST, `MaxPreAuthRequestBodyBytes` bounds how much request body data Kommander will read and digest before the shared-secret signature is proven. The default is `32 MiB`. Larger unauthenticated request bodies are refused before they reach the Raft handler. This matters most when the host's own request-size limit has been raised, or when REST snapshot chunks are large enough that their base64-encoded body approaches the limit.

REST shared-secret signatures are computed over the exact UTF-8 request bytes that Kommander sends. The transport serializes the request one time and signs those bytes. Then it sends the same bytes on the wire. This makes authentication deterministic across peers, and it avoids extra serialization work for each request.

## TLS Requirements

`RequireTls` controls one rule: authenticated traffic must arrive over TLS. The default is `true`.

With `RequireTls = true`, an authenticated request that doesn't use a secure transport gets the `TlsRequired` failure status.

Keep this setting enabled for a production cluster.

## Certificate Relaxation For Development Only

`AllowInsecureCertificateValidation` makes local development and some lab environments easier.

With this setting enabled on the client side, a gRPC channel or a REST handler bypasses the normal certificate validation.

That behavior is useful for a self-signed development certificate. Do not enable it in production.

## Certificate Thumbprint Pinning

A thumbprint is a hash that identifies one certificate. `TrustedServerCertificateThumbprints` lets a network client trust a specific allow-list of server certificate thumbprints only.

Kommander applies that list when it creates a shared gRPC channel. It also applies the list when a REST client builds its peer handlers.

`TrustedClientCertificateThumbprints` is the allow-list for an incoming `MutualTls` request. Use SHA-256 thumbprints in hexadecimal. Do not use `X509Certificate2.Thumbprint` as the source of truth. .NET gives the SHA-1 thumbprint there.

An empty list of trusted clients is dangerous for node authentication. With an empty list, any client certificate that completes the TLS handshake is trusted. The server executable doesn't start in `MutualTls` mode until you give at least one `--trusted-client-cert-thumbprint`. An embedded host must follow the same rule.

## REST Authentication Flow

For REST, `MapRestRaftRoutes()` installs middleware. The middleware authenticates each `/v1/raft/*` request before it reaches the Raft handlers.

With `SharedSecret` authentication enabled, a request goes through five steps.

1. The middleware buffers the request body.
2. It reads the configured signature header.
3. It reads the sender node header and the timestamp header. It also reads the nonce header.
4. `RaftTransportAuthenticator` validates the request.
5. An unauthenticated request receives `401 Unauthorized`.

```mermaid
sequenceDiagram
    participant S as Sending node
    participant M as REST middleware
    participant A as RaftTransportAuthenticator
    participant H as Raft handler
    S->>M: POST /v1/raft/* with signature headers
    Note over M: Buffer and digest the body, read the headers
    alt Body over MaxPreAuthRequestBodyBytes
        M-->>S: 413 Payload Too Large
    else Body within the limit
        M->>A: Validate
        alt Success
            A-->>M: Success
            M->>H: Forward the request
            H-->>S: Raft response
        else Any failure status
            A-->>M: Failure status
            M-->>S: 401 Unauthorized
        end
    end
```

With `MutualTls` authentication enabled, the REST middleware validates the client certificate from the TLS connection instead. Therefore, the host layer enforces the REST authentication. Each endpoint handler does not enforce it manually.

## gRPC Authentication Flow

For gRPC, `RaftService` calls `ValidateAuth()` at the start of each RPC handler.

With `SharedSecret` authentication enabled, a request goes through four steps.

1. The handler reads the metadata from the request.
2. It resolves the current transport security settings.
3. `RaftTransportAuthenticator` validates the request.
4. A failed authentication raises an `RpcException` with `StatusCode.Unauthenticated`.

On the client side, Kommander also signs the gRPC request metadata in the `SharedSecret` mode.

With `MutualTls` authentication enabled, `RaftService` validates the client certificate from the gRPC `HttpContext`. A gRPC client also presents the configured client certificate when it opens a shared channel.

## Recommended Setups

### Local Development

Use `NodeAuthenticationMode = Disabled`.

To test the authentication path, use these settings.

- `NodeAuthenticationMode = SharedSecret`
- `RequireTls = false`
- `AllowInsecureCertificateValidation = true`, but only with a self-signed certificate

### Production

Use the shared-secret authentication when one credential for the full cluster is sufficient.

- `NodeAuthenticationMode = SharedSecret`
- a strong `SharedSecret`
- `RequireTls = true`
- real certificate validation
- optional `TrustedServerCertificateThumbprints`, if you need certificate pinning

Use mutual TLS when each node must prove which node it is.

- `NodeAuthenticationMode = MutualTls`
- `RequireTls = true`
- `ClientCertificatePath` or `ClientCertificate`
- `TrustedClientCertificateThumbprints`
- optional `TrustedServerCertificateThumbprints`, for the pinning of an outbound peer.

Do not use `HttpAuthBearerToken` for a new production deployment.

## Fail-Closed Startup Checks

These checks make a configuration mistake fail at the start of the node. The mistake does not appear later as an unexplained failure of a peer connection.

All hosts, embedded or not, fail at startup for two combinations.

| Mode | Problem |
| --- | --- |
| `MutualTls` | No client certificate is configured. |
| `MutualTls` | `AllowInsecureCertificateValidation` is also on. |

The server executable also fails at startup for four more combinations.

| Mode | Problem |
| --- | --- |
| `SharedSecret` | `--node-shared-secret` is missing. |
| `MutualTls` | `--trusted-client-cert-thumbprint` is missing. |
| `MutualTls` | `--allow-plaintext-listener` is also set. |
| `Disabled` | The bind address is not loopback, and `--allow-unauthenticated-cluster` is missing. |

An embedded host doesn't get these four checks at startup. Review your configuration yourself. If the secret is missing in `SharedSecret` mode, the first authenticated request throws. A cleartext request in `MutualTls` mode fails that request with `TlsRequired` when `RequireTls` is on, or with `CertificateRequired` when it is off.

## Server CLI Flags

| Flag | Description |
| --- | --- |
| `--node-auth-mode` | `Disabled`, `SharedSecret`, or `MutualTls`. |
| `--node-shared-secret` | The shared secret of the `SharedSecret` mode. |
| `--node-auth-header` | The name of the header or the metadata for a shared-secret signature. |
| `--trusted-server-cert-thumbprint` | The SHA-256 thumbprint allow-list for the server certificates of the peers. |
| `--trusted-client-cert-thumbprint` | The SHA-256 thumbprint allow-list for the client certificates of the peers in `MutualTls` mode. |
| `--client-certificate` | The PKCS#12 client certificate for the peers in `MutualTls` mode. It defaults to `--https-certificate`. |
| `--client-certificate-password` | The password of the client certificate archive. |
| `--allow-insecure-certificate-validation` | A bypass of the outbound certificate validation, for development only. It is not allowed with `MutualTls`. |
| `--allow-unauthenticated-cluster` | Permits `--node-auth-mode Disabled` on a bind address that is not loopback, for development only. All Raft endpoints are then open to unauthenticated requests from the network. |
| `--allow-plaintext-listener` | Binds the cleartext HTTP listener even when an HTTPS certificate is configured. It is not allowed with `MutualTls`. |

## Related Pages

- [Configuration](../reference/configuration.md)
- [Hosting Endpoints](hosting-endpoints.md)
