# Authentication

PVE4J supports two authentication models:

- API token authentication
- Username/password authentication that first requests a Proxmox ticket

For most automation, API tokens are the better choice.

## API Token Authentication

### Recommended Create Methods

```java
Proxmox.create(host, port, apiToken);
Proxmox.create(host, port, apiToken, securityConfig);
```

### Token Format

PVE4J expects the full Proxmox token string:

```text
USER@REALM!TOKENID=SECRET
```

Example:

```text
automation@pve!deploy=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Example

```java
Proxmox proxmox = Proxmox.create(
    "pve.example.com",
    8006,
    System.getenv("PROXMOX_API_TOKEN")
);
```

## Username/Password Authentication

PVE4J can also log in with a username and password, obtain a Proxmox ticket, and reuse that ticket for future requests.

### Available Overloads

```java
Proxmox.createWithPassword(host, port, username, password);
Proxmox.createWithPassword(host, port, username, password, securityConfig);
Proxmox.createWithPassword(host, port, username, password, realm, securityConfig);
```

### Default Realm

If you do not pass a realm, PVE4J uses `pam`.

### Example

```java
Proxmox proxmox = Proxmox.createWithPassword(
    "pve.example.com",
    8006,
    "root",
    System.getenv("PROXMOX_PASSWORD")
);

Proxmox proxmoxPveRealm = Proxmox.createWithPassword(
    "pve.example.com",
    8006,
    "automation",
    System.getenv("PROXMOX_PASSWORD"),
    "pve",
    SecurityConfig.secure()
);
```

## Which One Should You Use?

### Prefer API Tokens When

- you run scheduled jobs
- you deploy from CI/CD
- you want narrower permissions
- you do not want to store a user password

### Use Username/Password When

- you explicitly need session login behavior
- your environment already manages account credentials that way
- you are building a tool around interactive user login

## Permission Model

PVE4J does not bypass Proxmox permissions. The client can only do what the authenticated identity is allowed to do.

If a request fails with `401` or `403`, check:

- the token or password
- the selected realm
- the ACL and role assignments in Proxmox
- the path you are trying to access

## Security Practices

- Do not hardcode tokens or passwords in source code.
- Load credentials from environment variables, a secret manager, or encrypted configuration.
- Use separate identities for automation and for human administration.
- Give the identity only the rights it needs.

Example:

```java
Proxmox proxmox = Proxmox.create(
    System.getenv("PROXMOX_HOST"),
    Integer.parseInt(System.getenv("PROXMOX_PORT")),
    System.getenv("PROXMOX_API_TOKEN")
);
```

## Related Pages

- [Client Configuration](Client-Configuration)
- [Access Control](Access-Control)
- [Error Handling](Error-Handling)
