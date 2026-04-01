# Getting Started

This page is the fastest way to get a working PVE4J client and make your first real calls.

## Prerequisites

- Java 21 or newer
- Access to a Proxmox VE host
- Either an API token or a username/password account with the right permissions

## Installation

### Gradle

```groovy
dependencies {
    implementation 'fr.freshperf:PVE4J:0.1.3'
}
```

### Maven

```xml
<dependency>
    <groupId>fr.freshperf</groupId>
    <artifactId>PVE4J</artifactId>
    <version>0.1.3</version>
</dependency>
```

## Create a Client

Use the lowercase package name used by the source code:

```java
import fr.freshperf.pve4j.Proxmox;
import fr.freshperf.pve4j.SecurityConfig;
```

### API Token

API tokens are the recommended option for automation.

```java
Proxmox proxmox = Proxmox.create(
    "pve.example.com",
    8006,
    System.getenv("PROXMOX_API_TOKEN")
);

Proxmox proxmoxLab = Proxmox.create(
    "192.168.1.20",
    8006,
    System.getenv("PROXMOX_API_TOKEN"),
    SecurityConfig.insecure()
);
```

### Username and Password

Use this when you need ticket-based login instead of a token.

```java
Proxmox proxmox = Proxmox.createWithPassword(
    "pve.example.com",
    8006,
    "root",
    System.getenv("PROXMOX_PASSWORD")
);

Proxmox proxmoxWithRealm = Proxmox.createWithPassword(
    "pve.example.com",
    8006,
    "automation",
    System.getenv("PROXMOX_PASSWORD"),
    "pve",
    SecurityConfig.secure()
);
```

## First Request

Every PVE4J API call is lazy until you call `.execute()`.

```java
import fr.freshperf.pve4j.entities.PveVersion;

PveVersion version = proxmox.getVersion().execute();
System.out.println(version.getVersion());
```

## First Navigation Example

The API is organized by domain and then by resource.

```java
proxmox.getCluster();
proxmox.getNodes();
proxmox.getAccess();
proxmox.getPools();
```

For a node-specific VM:

```java
var vm = proxmox.getNodes()
    .get("pve-node-01")
    .getQemu()
    .get(101);

var status = vm.getStatus().execute();
```

## First Task Example

Long-running Proxmox operations usually return a `PveTask`.

```java
import fr.freshperf.pve4j.entities.PveTask;

PveTask task = proxmox.getNodes()
    .get("pve-node-01")
    .getQemu()
    .get(101)
    .start()
    .waitForCompletion(proxmox)
    .execute();

System.out.println(task.getUpid());
```

## Common Next Steps

1. Read [Authentication](Authentication) if you need to choose between token and password login.
2. Read [Request API](Request-API) to understand retries, chaining, and lazy execution.
3. Read [Task Handling](Task-Handling) if you automate create, clone, backup, or migrate workflows.
4. Go to [VM Management](VM-Management) or [Container Management](Container-Management) for real examples.

## Shutdown on Application Exit

PVE4J uses shared thread resources for task polling and callbacks. Shut them down once when your application stops:

```java
Proxmox.shutdownGlobalResources();
```

## Good Defaults

- Prefer API tokens for automation.
- Keep `SecurityConfig.secure()` in production.
- Use `SecurityConfig.insecure()` only for labs or self-signed environments you control.
- Treat `.execute()` as the network boundary in your code.

## If You Want a Quick Map

- [Coverage and Limitations](Coverage-and-Limitations)
- [Cluster Operations](Cluster-Operations)
- [Node Management](Node-Management)
- [Storage Management](Storage-Management)
