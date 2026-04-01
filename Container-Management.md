# Container Management

LXC container operations start from:

```java
var lxc = proxmox.getNodes().get("pve-node-01").getLxc();
```

## What Is Available

- list containers
- create containers
- inspect status, config, and pending changes
- inspect interfaces
- check feature availability
- lifecycle operations
- clone, migrate, and convert to template
- delete containers
- manage snapshots

## List Containers

```java
var containers = lxc.getIndex().execute();
```

## Select One Container

```java
var container = lxc.get(201);
```

## Create a Container

`ostemplate` is required.

```java
import fr.freshperf.pve4j.entities.nodes.node.lxc.PveLxcCreateOptions;

var task = lxc.create(
    201,
    PveLxcCreateOptions.builder()
        .ostemplate("local:vztmpl/debian-12-standard_12.2-1_amd64.tar.zst")
        .hostname("app-ct-201")
        .description("Application container")
        .memory(2048)
        .swap(512)
        .cores(2)
        .rootfs("local-lvm:8")
        .net(0, "name=eth0,bridge=vmbr0,ip=dhcp")
        .unprivileged(true)
        .onboot(true)
        .build()
)
    .waitForCompletion(proxmox)
    .execute();
```

## Read Current State

```java
var status = container.getStatus().execute();
var config = container.getConfig().execute();
var pending = container.getPending().execute();
```

## Inspect Interfaces

```java
var interfaces = container.getInterfaces().execute();
```

## Check Feature Availability

Supported features are:

- `snapshot`
- `clone`
- `copy`

Example:

```java
var feature = container.getFeature("snapshot").execute();
```

## Update Configuration

```java
import fr.freshperf.pve4j.entities.nodes.node.lxc.PveLxcConfigUpdateOptions;

container.updateConfig(
    PveLxcConfigUpdateOptions.builder()
        .memory(4096)
        .cores(4)
        .onboot(true)
        .tags("prod;web")
        .net(0, "name=eth0,bridge=vmbr0,ip=10.10.20.60/24,gw=10.10.20.1")
)
    .execute();
```

## Lifecycle Operations

Available methods:

- `start()`
- `stop()`
- `shutdown()`
- `reboot()`
- `suspend()`
- `resume()`
- `delete()`

Example:

```java
container.start()
    .waitForCompletion(proxmox)
    .execute();
```

## Clone a Container

```java
import fr.freshperf.pve4j.entities.nodes.node.lxc.PveLxcCloneOptions;

container.cloneContainer(
    301,
    PveLxcCloneOptions.builder()
        .hostname("app-ct-301")
        .description("Cloned from 201")
        .target("pve-node-02")
        .storage("fast-ssd")
        .full(true)
)
    .waitForCompletion(proxmox)
    .execute();
```

## Migrate a Container

```java
import fr.freshperf.pve4j.entities.nodes.node.lxc.PveLxcMigrateOptions;

container.migrate(
    "pve-node-02",
    PveLxcMigrateOptions.builder()
        .online(true)
        .targetStorage("fast-ssd")
        .timeout(1800)
)
    .waitForCompletion(proxmox)
    .execute();
```

## Convert to Template

```java
container.template().execute();
```

## Delete a Container

```java
container.delete()
    .waitForCompletion(proxmox)
    .execute();
```

## Related Pages

- [Snapshot Management](Snapshot-Management)
- [Task Handling](Task-Handling)
- [Coverage and Limitations](Coverage-and-Limitations)
