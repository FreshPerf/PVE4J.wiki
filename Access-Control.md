# Access Control

Access and authentication endpoints live under `proxmox.getAccess()`.

This part of PVE4J is mostly read-oriented, with ticket creation for username/password authentication.

## What Is Available

- `getIndex()`
- `getTicket(...)`
- `getUsers()`
- `getGroups()`
- `getRoles()`
- `getAcl()`
- `getDomains()`
- `getDomain(realm)`

## Request a Ticket Manually

Normally you will use `Proxmox.createWithPassword(...)`, but you can also request a ticket directly:

```java
var ticket = proxmox.getAccess()
    .getTicket("root", System.getenv("PROXMOX_PASSWORD"), "pam")
    .execute();
```

## List Users

```java
var users = proxmox.getAccess().getUsers().getIndex().execute();
var root = proxmox.getAccess().getUsers().get("root@pam").execute();
```

## List Groups

```java
var groups = proxmox.getAccess().getGroups().getIndex().execute();
var admins = proxmox.getAccess().getGroups().get("admins").execute();
```

## List Roles

```java
var roles = proxmox.getAccess().getRoles().getIndex().execute();
var auditor = proxmox.getAccess().getRoles().get("PVEAuditor").execute();
```

## Read ACLs

```java
var acls = proxmox.getAccess().getAcl().execute();
```

## Read Authentication Domains

```java
var domains = proxmox.getAccess().getDomains().execute();
var pamConfig = proxmox.getAccess().getDomain("pam").execute();
```

`getDomain(...)` returns `ProxmoxRequest<JsonElement>`. After `.execute()`, you receive the raw `JsonElement` payload from Proxmox.

## Scope Limits

This surface currently focuses on discovery and authentication.

PVE4J does not currently expose write operations for users, groups, roles, or ACLs through typed facades.

## Related Pages

- [Authentication](Authentication)
- [Error Handling](Error-Handling)
- [Coverage and Limitations](Coverage-and-Limitations)
