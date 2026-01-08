# Client Configuration

This guide covers how to configure the Proxmox4J client for different environments and security requirements.

## Basic Client Creation

### Using API Token (Recommended)

The simplest way to create a client with an API token:

```java
import fr.freshperf.proxmox4j.Proxmox;

Proxmox proxmox = Proxmox.create(
    "pve.example.com",  // Proxmox host
    8006,               // API port
    "root@pam!mytoken=secret"  // API token
);
```

This uses the default secure configuration with full SSL/TLS verification.

### Using Username/Password

For username/password authentication:

```java
import fr.freshperf.proxmox4j.Proxmox;
import fr.freshperf.proxmox4j.throwable.ProxmoxAPIError;

try {
    // With default PAM realm
    Proxmox proxmox = Proxmox.createWithPassword(
        "pve.example.com",
        8006,
        "root",
        "your-password"
    );
    
    // With custom realm
    Proxmox proxmox = Proxmox.createWithPassword(
        "pve.example.com",
        8006,
        "admin",
        "password",
        "ldap",  // realm
        SecurityConfig.secure()
    );
} catch (ProxmoxAPIError | InterruptedException e) {
    System.err.println("Authentication failed: " + e.getMessage());
}
```

The `createWithPassword()` method authenticates with Proxmox and stores the session ticket for subsequent requests.

## Security Configuration

Proxmox4J provides flexible security configuration through the `SecurityConfig` class.

### Default Secure Configuration

The default configuration is secure and suitable for production:

```java
Proxmox proxmox = Proxmox.create("pve.example.com", 8006, "token");
// Equivalent to:
Proxmox proxmox = Proxmox.create("pve.example.com", 8006, "token", SecurityConfig.secure());
```

This configuration:
- Validates SSL certificates
- Verifies hostname matches certificate
- Rejects self-signed certificates

### Insecure Configuration (Development)

For development environments with self-signed certificates:

```java
import fr.freshperf.proxmox4j.SecurityConfig;

Proxmox proxmox = Proxmox.create(
    "192.168.1.100",
    8006,
    "root@pam!mytoken=secret",
    SecurityConfig.insecure()
);
```

This configuration:
- Accepts any SSL certificate (including self-signed)
- Skips hostname verification
- **Should NOT be used in production**

### Custom Security Configuration

For fine-grained control, use the builder pattern:

```java
SecurityConfig customConfig = SecurityConfig.builder()
    .disableSslVerification()      // Accept any certificate
    .enableHostnameVerification()  // But still verify hostname
    .build();

Proxmox proxmox = Proxmox.create("pve.example.com", 8006, "token", customConfig);
```

Or inversely:

```java
SecurityConfig customConfig = SecurityConfig.builder()
    .enableSslVerification()       // Verify certificates
    .disableHostnameVerification() // But skip hostname check
    .build();
```

## API Token Format

Proxmox API tokens follow this format:

```
USER@REALM!TOKENID=SECRET
```

Where:
- `USER` - Username (e.g., `root`)
- `REALM` - Authentication realm (e.g., `pam`, `pve`)
- `TOKENID` - Token identifier
- `SECRET` - Token secret (UUID)

### Example Tokens

```java
// Root user with PAM authentication
String token = "root@pam!myapp=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx";

// Custom user with PVE authentication
String token = "admin@pve!automation=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy";
```

## Connection Parameters

### Host

The Proxmox host can be:
- Fully qualified domain name: `pve.example.com`
- Hostname: `proxmox01`
- IP address: `192.168.1.100`

### Port

Common ports:
- `8006` - Default Proxmox web interface port (HTTPS)
- `443` - Alternative HTTPS port if configured

### Protocol

Proxmox4J always uses HTTPS. The protocol is automatically added to the host.

## Environment-Specific Configurations

### Production Configuration

```java
public class ProxmoxConfig {
    public static Proxmox createProductionClient() {
        return Proxmox.create(
            System.getenv("PROXMOX_HOST"),
            Integer.parseInt(System.getenv("PROXMOX_PORT")),
            System.getenv("PROXMOX_TOKEN"),
            SecurityConfig.secure()
        );
    }
}
```

Use environment variables for sensitive configuration:

```bash
export PROXMOX_HOST=pve.example.com
export PROXMOX_PORT=8006
export PROXMOX_TOKEN=root@pam!mytoken=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Development Configuration

```java
public class ProxmoxConfig {
    public static Proxmox createDevClient() {
        return Proxmox.create(
            "localhost",
            8006,
            "root@pam!dev=dev-token",
            SecurityConfig.insecure()
        );
    }
}
```

### Testing Configuration

For integration tests:

```java
import org.junit.jupiter.api.BeforeAll;

public class ProxmoxIntegrationTest {
    private static Proxmox proxmox;
    
    @BeforeAll
    public static void setup() {
        String host = System.getProperty("test.proxmox.host", "localhost");
        int port = Integer.parseInt(System.getProperty("test.proxmox.port", "8006"));
        String token = System.getProperty("test.proxmox.token");
        
        proxmox = Proxmox.create(host, port, token, SecurityConfig.insecure());
    }
}
```

Run tests with:

```bash
./gradlew test -Dtest.proxmox.host=192.168.1.100 \
               -Dtest.proxmox.port=8006 \
               -Dtest.proxmox.token="root@pam!test=secret"
```

## Configuration Best Practices

### 1. Never Hardcode Credentials

Bad:
```java
Proxmox proxmox = Proxmox.create("pve.example.com", 8006, "root@pam!app=secret-key");
```

Good:
```java
Proxmox proxmox = Proxmox.create(
    System.getenv("PROXMOX_HOST"),
    Integer.parseInt(System.getenv("PROXMOX_PORT")),
    System.getenv("PROXMOX_TOKEN")
);
```

### 2. Use Appropriate Security Settings

- **Production**: Always use `SecurityConfig.secure()`
- **Development**: Use `SecurityConfig.insecure()` only with self-signed certs
- **CI/CD**: Configure proper SSL certificates rather than disabling verification

### 3. Validate Configuration

```java
public static Proxmox createClient() {
    String host = System.getenv("PROXMOX_HOST");
    String portStr = System.getenv("PROXMOX_PORT");
    String token = System.getenv("PROXMOX_TOKEN");
    
    if (host == null || portStr == null || token == null) {
        throw new IllegalStateException("Proxmox configuration is incomplete");
    }
    
    int port;
    try {
        port = Integer.parseInt(portStr);
    } catch (NumberFormatException e) {
        throw new IllegalStateException("Invalid port number: " + portStr);
    }
    
    return Proxmox.create(host, port, token);
}
```

### 4. Connection Pooling

The Proxmox client can be reused across multiple requests. Create one instance and share it:

```java
public class ProxmoxManager {
    private static final Proxmox INSTANCE = Proxmox.create(
        System.getenv("PROXMOX_HOST"),
        Integer.parseInt(System.getenv("PROXMOX_PORT")),
        System.getenv("PROXMOX_TOKEN")
    );
    
    public static Proxmox getInstance() {
        return INSTANCE;
    }
}
```

## HTTP Client Configuration

Proxmox4J uses Java's built-in `HttpClient` under the hood. The client is automatically configured with:

- Connection timeout: Default system timeout
- Request timeout: No timeout (long-running tasks are supported)
- SSL context: Based on `SecurityConfig`

## Troubleshooting

### SSL Certificate Validation Failures

**Symptom**: `SSLHandshakeException` or certificate validation errors

**Solutions**:
1. Ensure you're using a valid SSL certificate in production
2. For self-signed certificates, use `SecurityConfig.insecure()` (development only)
3. Import the self-signed certificate into Java's trust store

### Hostname Verification Failures

**Symptom**: Hostname verification errors

**Solutions**:
1. Ensure your certificate includes the correct hostname/IP
2. Use the hostname that matches the certificate
3. Temporarily disable hostname verification for testing (not recommended for production)

### Connection Timeout

**Symptom**: Connection takes too long or times out

**Solutions**:
1. Verify network connectivity to Proxmox host
2. Check firewall rules
3. Ensure Proxmox API is running (port 8006 accessible)

## Next Steps

- [Authentication](Authentication) - Detailed authentication guide
- [Security Configuration](Security-Configuration) - Advanced security topics
- [Getting Started](Getting-Started) - Basic usage examples
