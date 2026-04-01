# Client Configuration

PVE4J keeps client configuration intentionally small. The main user-facing configuration surface is `SecurityConfig`.

## Connection Inputs

When creating a `Proxmox` client you provide:

- `host`
- `port`
- authentication data
- optionally a `SecurityConfig`

PVE4J builds an HTTPS API base URL from that information.

## Default Behavior

If you do not pass a `SecurityConfig`, PVE4J uses `SecurityConfig.secure()`.

```java
Proxmox proxmox = Proxmox.create("pve.example.com", 8006, token);
```

This is equivalent to:

```java
Proxmox proxmox = Proxmox.create(
    "pve.example.com",
    8006,
    token,
    SecurityConfig.secure()
);
```

## Security Modes

### Secure Mode

```java
SecurityConfig.secure();
```

Use this in production.

- SSL certificate verification enabled
- hostname verification enabled

### Insecure Mode

```java
SecurityConfig.insecure();
```

Use this only in environments you control.

- SSL certificate verification disabled
- hostname verification disabled

### Custom Mode

```java
SecurityConfig config = SecurityConfig.builder()
    .disableSslVerification()
    .enableHostnameVerification()
    .build();
```

Available builder methods:

- `disableSslVerification()`
- `enableSslVerification()`
- `disableHostnameVerification()`
- `enableHostnameVerification()`
- `disableAll()`
- `build()`

## Practical Recommendations

### Production

```java
Proxmox proxmox = Proxmox.create(host, 8006, token, SecurityConfig.secure());
```

### Lab With Self-Signed Certificates

```java
Proxmox proxmox = Proxmox.create(host, 8006, token, SecurityConfig.insecure());
```

## Advanced Access

You can access the underlying HTTP client with:

```java
proxmox.getHttpClient();
```

That is mainly useful for advanced internal integrations. For normal use, prefer the typed facades exposed by `Proxmox`.

## What Is Not a First-Class Client Setting Today

PVE4J does not currently expose a high-level public builder for:

- proxy configuration
- request interceptors
- custom headers at the client level
- custom per-client executors
- rich transport timeout tuning on the public API surface

The library intentionally keeps the public configuration story simple.

## Related Pages

- [Authentication](Authentication)
- [Request API](Request-API)
- [Error Handling](Error-Handling)
