# Snapshot Management

PVE4J supports snapshot management for both QEMU VMs and LXC containers.

## QEMU Snapshots

Start from:

```java
var snapshots = proxmox.getNodes()
    .get("pve-node-01")
    .getQemu()
    .get(101)
    .getSnapshots();
```

### List Snapshots

```java
var allSnapshots = snapshots.list().execute();
```

### Create a Snapshot

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.snapshot.PveQemuSnapshotCreateOptions;

snapshots.create(
    "before-upgrade",
    PveQemuSnapshotCreateOptions.builder()
        .description("State before package upgrade")
        .vmstate(true)
)
    .waitForCompletion(proxmox)
    .execute();
```

### Read Snapshot Config

```java
var snapshot = snapshots.get("before-upgrade");
var config = snapshot.getConfig().execute();
```

### Update Snapshot Description

```java
snapshot.updateConfig(
    PveQemuSnapshotUpdateOptions.builder()
        .description("Rollback point before release 2026.04")
).execute();
```

### Roll Back

```java
snapshot.rollback(true)
    .waitForCompletion(proxmox)
    .execute();
```

### Delete

```java
snapshot.delete(true)
    .waitForCompletion(proxmox)
    .execute();
```

## LXC Snapshots

Start from:

```java
var snapshots = proxmox.getNodes()
    .get("pve-node-01")
    .getLxc()
    .get(201)
    .getSnapshots();
```

### List

```java
var allSnapshots = snapshots.list().execute();
```

### Create

```java
import fr.freshperf.pve4j.entities.nodes.node.lxc.snapshot.PveLxcSnapshotCreateOptions;

snapshots.create(
    "before-upgrade",
    PveLxcSnapshotCreateOptions.builder()
        .description("Container state before upgrade")
)
    .waitForCompletion(proxmox)
    .execute();
```

### Read, Update, Roll Back, Delete

```java
var snapshot = snapshots.get("before-upgrade");

var config = snapshot.getConfig().execute();

snapshot.updateConfig(
    PveLxcSnapshotUpdateOptions.builder().description("Safe rollback point")
).execute();

snapshot.rollback(true)
    .waitForCompletion(proxmox)
    .execute();

snapshot.delete(true)
    .waitForCompletion(proxmox)
    .execute();
```

## Notes

- Snapshot operations usually return a `PveTask` and can be combined with `.waitForCompletion(proxmox)`.
- QEMU snapshot creation can optionally include VM RAM state with `vmstate(true)`.
- Rollback can stop or restart the guest depending on the chosen operation and guest state.

## Related Pages

- [VM Management](VM-Management)
- [Container Management](Container-Management)
- [Task Handling](Task-Handling)
