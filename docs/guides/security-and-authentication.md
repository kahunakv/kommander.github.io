# Security And Authentication

Kommander nodes send Raft messages to each other: votes, heartbeats, and log entries. Transport security makes sure that only members of your cluster can send these messages to a node, and that the traffic uses TLS.

Authentication is off by default (`NodeAuthenticationMode = Disabled`). A node then accepts node-to-node requests without a check of the sender. This is acceptable for local development and in-memory tests. For a production cluster on a network, turn on authentication before the cluster carries real data.

The settings apply to the node-to-node REST traffic and gRPC traffic. You configure them through `RaftConfiguration.TransportSecurity`. This page gives the supported authentication modes, how Kommander enforces TLS, and how to configure mutual TLS when each node needs its own transport identity. For a quick choice, see [Recommended Setups](#recommended-setups).

## The Primary Configuration Object

`RaftTransportSecurityOptions` holds the security settings of the network transport:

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

The primary fields are:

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

Kommander gives three authentication modes:

- `Disabled`
- `SharedSecret`
- `MutualTls`

### Disabled

`Disabled` means that Kommander does not enforce transport authentication.

That mode is convenient for local development and in-memory tests. It is not correct for production network traffic.

### SharedSecret

`SharedSecret` signs the node-to-node requests with a cluster secret, and the receiver validates each one. See [What Shared-Secret Authentication Checks](#what-shared-secret-authentication-checks).

This mode authenticates the membership in the cluster. It does not authenticate a specific node identity. Each node with the shared secret can sign as a cluster member. Therefore, rotate the secret as a credential of the full cluster.

### MutualTls

`MutualTls` authenticates the peers during the TLS handshake.

In this mode:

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

Kommander loads the client certificate one time. It then caches it for the life of the process. To rotate a certificate, add the new thumbprint to the trust list of every node first. Then restart each node with the new certificate.

An embedded host must also make Kestrel ask for a client certificate during the TLS handshake. Otherwise, every peer call fails with `CertificateRequired`. The server executable does this for you. `AllowCertificate` does not work here, because it needs TLS renegotiation and HTTP/2 forbids that:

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

Every caller on that port must then present a certificate, so keep public API traffic on another port.

## Legacy Bearer Token Compatibility

`HttpAuthBearerToken` is still on `RaftConfiguration`. It is a legacy compatibility setting.

Internally, `GetEffectiveTransportSecurity()` uses `HttpAuthBearerToken` in these conditions:

- `TransportSecurity.SharedSecret` is empty.
- `HttpAuthBearerToken` has a value.
- `NodeAuthenticationMode` is not `MutualTls`.

That fallback keeps the older REST-based configurations valid. A new configuration must use `TransportSecurity.SharedSecret`.

## What Shared-Secret Authentication Checks

For an authenticated network request, Kommander signs and validates fields that include:

- the HTTP method or the gRPC method
- the request path or the RPC name
- the sender node
- the timestamp
- the nonce, a value that the sender uses for one request only
- the request body.

These checks stop an unsigned or forged request, and a replay, where an attacker captures a valid request and sends it again.

`RaftTransportAuthenticator` runs the checks in this order and stops at the first failure:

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

REST shared-secret signatures are computed over the exact UTF-8 request bytes that Kommander sends. The transport serializes once, signs those bytes, and sends the same bytes on the wire. This keeps authentication deterministic across peers and avoids extra per-request serialization work.

## TLS Requirements

`RequireTls` controls one rule: authenticated traffic must arrive over TLS. The default is `true`.

With `RequireTls = true`, Kommander rejects an authenticated request that does not use a secure transport.

Keep this setting enabled for a production cluster.

## Certificate Relaxation For Development Only

`AllowInsecureCertificateValidation` makes local development and some lab environments easier.

With this setting enabled on the client side, a gRPC channel or a REST handler bypasses the normal certificate validation.

That behavior is useful for a self-signed development certificate. Do not enable it in production.

## Certificate Thumbprint Pinning

A thumbprint is a hash that identifies one certificate. `TrustedServerCertificateThumbprints` lets a network client trust a specific allow-list of server certificate thumbprints only.

Kommander applies that list when it creates a shared gRPC channel. It also applies the list when a REST client builds its peer handlers.

`TrustedClientCertificateThumbprints` is the allow-list for an incoming `MutualTls` request. Use SHA-256 thumbprints in hexadecimal. Do not use `X509Certificate2.Thumbprint` as the source of truth, because .NET gives the SHA-1 thumbprint there.

An empty list of trusted clients is dangerous for node authentication. It accepts each client certificate that completes the TLS handshake. The server executable rejects `MutualTls` without a minimum of one `--trusted-client-cert-thumbprint`. An embedded host must keep the same rule.

## REST Authentication Flow

For REST, `MapRestRaftRoutes()` installs middleware. The middleware authenticates each `/v1/raft/*` request before it reaches the Raft handlers.

With `SharedSecret` authentication enabled:

1. The middleware buffers the request body.
2. It reads the configured signature header.
3. It reads the sender node header, the timestamp header, and the nonce header.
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

With `SharedSecret` authentication enabled:

1. The handler reads the metadata from the request.
2. It resolves the current transport security settings.
3. `RaftTransportAuthenticator` validates the request.
4. A failed authentication raises an `RpcException` with `StatusCode.Unauthenticated`.

On the client side, Kommander also signs the gRPC request metadata in the `SharedSecret` mode.

With `MutualTls` authentication enabled, `RaftService` validates the client certificate from the gRPC `HttpContext`. A gRPC client also presents the configured client certificate when it opens a shared channel.

## Recommended Setups

### Local Development

Use this setting:

- `NodeAuthenticationMode = Disabled`

Use these settings instead to test the authentication path:

- `NodeAuthenticationMode = SharedSecret`
- `RequireTls = false`
- `AllowInsecureCertificateValidation = true`, but only with a self-signed certificate

### Production

Use the shared-secret authentication when one credential for the full cluster is sufficient:

- `NodeAuthenticationMode = SharedSecret`
- a strong `SharedSecret`
- `RequireTls = true`
- real certificate validation
- optional `TrustedServerCertificateThumbprints`, if you need certificate pinning

Use mutual TLS when each node must prove its own identity:

- `NodeAuthenticationMode = MutualTls`
- `RequireTls = true`
- `ClientCertificatePath` or `ClientCertificate`
- `TrustedClientCertificateThumbprints`
- optional `TrustedServerCertificateThumbprints`, for the pinning of an outbound peer.

Do not use `HttpAuthBearerToken` for a new production deployment.

## Fail-Closed Startup Checks

These checks make a configuration mistake fail at the start of the node. The mistake does not appear later as an unexplained failure of a peer connection.

Every host, embedded or not, fails the startup for these combinations:

- `MutualTls` without a client certificate
- `MutualTls` together with `AllowInsecureCertificateValidation`

The server executable also fails the startup for these combinations:

- `SharedSecret` without `--node-shared-secret`
- `MutualTls` without a `--trusted-client-cert-thumbprint`
- `MutualTls` together with `--allow-plaintext-listener`
- `Disabled` on a bind address that is not loopback, unless you pass `--allow-unauthenticated-cluster`

An embedded host does not get these four checks at startup, so review your own configuration. `SharedSecret` without a secret throws on the first authenticated request. A cleartext request in `MutualTls` mode fails that request with `TlsRequired` when `RequireTls` is on, or with `CertificateRequired` when it is off.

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
| `--allow-insecure-certificate-validation` | A bypass of the outbound certificate validation, for development only. Kommander rejects it with `MutualTls`. |
| `--allow-unauthenticated-cluster` | Permits `--node-auth-mode Disabled` on a bind address that is not loopback, for development only. Every Raft endpoint then accepts unauthenticated requests from the network. |
| `--allow-plaintext-listener` | Binds the cleartext HTTP listener even when an HTTPS certificate is configured. Kommander rejects it with `MutualTls`. |

## Related Pages

- [Configuration](../reference/configuration.md)
- [Hosting Endpoints](hosting-endpoints.md)
