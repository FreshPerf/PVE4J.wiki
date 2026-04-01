# PVE4J Wiki

PVE4J is a Java 21 client for the Proxmox VE API. It wraps the HTTP API behind a fluent, typed Java API built around lazy `ProxmoxRequest<T>` objects.

This wiki is written from the current codebase, not from older releases. If a page in the repository says something else, trust the wiki page that links from here.

## Start Here

- [Getting Started](Getting-Started) for installation, first client creation, and first requests
- [Authentication](Authentication) for API tokens, username/password login, and realm handling
- [Client Configuration](Client-Configuration) for SSL and hostname verification settings
- [Request API](Request-API) for the lazy execution model and fluent request chaining
- [Task Handling](Task-Handling) for waiting on long-running Proxmox tasks
- [Coverage and Limitations](Coverage-and-Limitations) for what PVE4J supports today and what it does not

## What PVE4J Covers Best Today

| Area | Status | Notes |
|---|---|---|
| QEMU VMs | Strong | Creation, lifecycle, config, clone, migrate, backup, snapshots, firewall, guest agent, cloud-init, VNC |
| LXC containers | Good | Creation, lifecycle, config, clone, migrate, snapshots, feature checks |
| Cluster | Good | Cluster status, resources, next VMID, HA resources |
| Pools | Good | Create, update, delete, inspect, add/remove members |
| Storage | Basic | Node-scoped storage listing, status, content, RRD |
| Access control | Basic | Ticket auth, list/get users, groups, roles, list ACLs, auth domains |

## Important Reality Check

PVE4J is not yet a full Proxmox surface.

- It does not cover the entire official API.
- QEMU is currently the most mature area.
- Storage support is node-scoped and mostly read-oriented.
- Access management is mostly read-only apart from ticket creation.
- Cluster SDN, cluster firewall, top-level storage APIs, and many node subsystems are still outside the current scope.

See [Coverage and Limitations](Coverage-and-Limitations) for a more precise map.

## Core Concepts

- The entry point is `Proxmox`.
- Most API methods return `ProxmoxRequest<T>`.
- Requests are lazy until you call `.execute()`.
- Long-running operations usually return a `PveTask`.
- You can add retries, poll for completion, configure timeouts, or register completion callbacks before execution.

## Minimal Example

```java
import fr.freshperf.pve4j.Proxmox;
import fr.freshperf.pve4j.entities.PveVersion;

Proxmox proxmox = Proxmox.create(
    "pve.example.com",
    8006,
    System.getenv("PROXMOX_API_TOKEN")
);

PveVersion version = proxmox.getVersion().execute();
System.out.println(version.getVersion());
```

## Main Navigation

### Fundamentals

- [Getting Started](Getting-Started)
- [Authentication](Authentication)
- [Client Configuration](Client-Configuration)
- [Request API](Request-API)
- [Task Handling](Task-Handling)
- [Error Handling](Error-Handling)
- [Coverage and Limitations](Coverage-and-Limitations)

### Infrastructure

- [Cluster Operations](Cluster-Operations)
- [Node Management](Node-Management)
- [Storage Management](Storage-Management)
- [Access Control](Access-Control)
- [Pool Management](Pool-Management)

### Compute

- [VM Management](VM-Management)
- [Container Management](Container-Management)
- [Snapshot Management](Snapshot-Management)
- [Firewall Management](Firewall-Management)

### Project

- [Contributing](Contributing)
- [GitHub Repository](https://github.com/FreshPerf/PVE4J)
- [Proxmox VE API Viewer](https://pve.proxmox.com/pve-docs/api-viewer/)

## Recommended Reading Order

1. [Getting Started](Getting-Started)
2. [Authentication](Authentication)
3. [Request API](Request-API)
4. [Task Handling](Task-Handling)
5. One domain page such as [VM Management](VM-Management) or [Container Management](Container-Management)
