# Snapshot Management

This guide covers QEMU VM snapshot management using PVE4J.

## Table of Contents

- [Listing Snapshots](#listing-snapshots)
- [Creating Snapshots](#creating-snapshots)
- [Snapshot Information](#snapshot-information)
- [Updating Snapshots](#updating-snapshots)
- [Deleting Snapshots](#deleting-snapshots)
- [Rolling Back to Snapshots](#rolling-back-to-snapshots)
- [Best Practices](#best-practices)

## Listing Snapshots

### List All Snapshots for a VM

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.snapshot.PveQemuSnapshot;
import java.util.List;

try {
    List<PveQemuSnapshot> snapshots = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .list()
            .execute();
    
    for (PveQemuSnapshot snapshot : snapshots) {
        System.out.printf("Name: %s, Description: %s, Time: %d%n",
                snapshot.getName(), 
                snapshot.getDescription(),
                snapshot.getSnaptime());
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Filter Out "current" State

The snapshot list includes a special `current` entry representing the current VM state:

```java
try {
    List<PveQemuSnapshot> snapshots = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .list()
            .execute();
    
    // Filter out "current" state
    List<PveQemuSnapshot> realSnapshots = snapshots.stream()
            .filter(s -> !"current".equals(s.getName()))
            .toList();
    
    System.out.println("Found " + realSnapshots.size() + " snapshots");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Creating Snapshots

### Simple Snapshot

```java
import fr.freshperf.pve4j.entities.PveTask;

try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .create("pre-upgrade")
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Snapshot created: " + task.getUpid());
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Snapshot with Description

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.snapshot.PveQemuSnapshotCreateOptions;

try {
    PveQemuSnapshotCreateOptions options = PveQemuSnapshotCreateOptions.builder()
            .description("Snapshot before system upgrade on 2024-01-15")
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .create("pre-upgrade", options)
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Snapshot created with description!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Snapshot with VM State (RAM)

Including VM state captures the memory contents, allowing you to restore the exact running state:

```java
try {
    PveQemuSnapshotCreateOptions options = PveQemuSnapshotCreateOptions.builder()
            .description("Full state snapshot including RAM")
            .vmstate(true)  // Include memory state
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .create("full-state-snap", options)
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Full state snapshot created!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

**Note:** VM state snapshots are larger and take longer to create, but allow restoring the VM to an exact running state.

## Snapshot Information

### Get Snapshot Configuration

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.snapshot.PveQemuSnapshotConfig;

try {
    PveQemuSnapshotConfig config = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .get("pre-upgrade")
            .getConfig()
            .execute();
    
    System.out.println("Description: " + config.getDescription());
    System.out.println("Memory at snapshot: " + config.getMemory() + " MB");
    System.out.println("Cores at snapshot: " + config.getCores());
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Updating Snapshots

### Update Snapshot Description

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.snapshot.PveQemuSnapshotUpdateOptions;

try {
    PveQemuSnapshotUpdateOptions options = PveQemuSnapshotUpdateOptions.builder()
            .description("Updated: Pre-upgrade snapshot - verified working")
            .build();
    
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .get("pre-upgrade")
            .updateConfig(options)
            .execute();
    
    System.out.println("Snapshot description updated!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Deleting Snapshots

### Simple Delete

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .get("old-snapshot")
            .delete()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Snapshot deleted!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Force Delete

Use force when the snapshot is a parent of other snapshots:

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .get("parent-snapshot")
            .delete(true)  // Force delete
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Snapshot force deleted!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Rolling Back to Snapshots

### Simple Rollback

**Warning:** Rolling back will stop the VM if it's running!

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .get("pre-upgrade")
            .rollback()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM rolled back to snapshot!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Rollback with Auto-Start

Start the VM after rollback if it was running before:

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .get("pre-upgrade")
            .rollback(true)  // Auto-start after rollback
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM rolled back and started!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Best Practices

### 1. Use Descriptive Names and Descriptions

```java
String timestamp = java.time.LocalDateTime.now()
        .format(java.time.format.DateTimeFormatter.ofPattern("yyyy-MM-dd_HH-mm"));
String snapName = "backup-" + timestamp;

PveQemuSnapshotCreateOptions options = PveQemuSnapshotCreateOptions.builder()
        .description("Automated backup before deployment #" + deploymentId)
        .build();

proxmox.getNodes()
        .get("pve-node-01")
        .getQemu()
        .get(100)
        .getSnapshots()
        .create(snapName, options)
        .waitForCompletion(proxmox)
        .execute();
```

### 2. Always Wait for Completion

```java
// Good - wait for snapshot to complete
PveTask task = vm.getSnapshots()
        .create("backup")
        .waitForCompletion(proxmox)
        .execute();

// Risky - snapshot might still be in progress
PveTask task = vm.getSnapshots()
        .create("backup")
        .execute();
```

### 3. Check VM State Before Operations

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuStatus;

PveQemuStatus status = vm.getStatus().execute();
boolean wasRunning = "running".equals(status.getStatus());

// For rollback - warn if VM is running
if (wasRunning) {
    System.out.println("Warning: VM is running, will be stopped for rollback");
}

vm.getSnapshots()
        .get("pre-upgrade")
        .rollback(wasRunning)  // Auto-start only if was running
        .waitForCompletion(proxmox)
        .execute();
```

### 4. Clean Up Old Snapshots

```java
import java.time.Instant;

List<PveQemuSnapshot> snapshots = vm.getSnapshots().list().execute();
long thirtyDaysAgo = Instant.now().minusSeconds(30 * 24 * 60 * 60).getEpochSecond();

for (PveQemuSnapshot snapshot : snapshots) {
    if (!"current".equals(snapshot.getName()) && 
        snapshot.getSnaptime() != null && 
        snapshot.getSnaptime() < thirtyDaysAgo) {
        
        System.out.println("Deleting old snapshot: " + snapshot.getName());
        vm.getSnapshots()
                .get(snapshot.getName())
                .delete()
                .waitForCompletion(proxmox)
                .execute();
    }
}
```

### 5. Consider VM State Carefully

```java
// For short-term checkpoints - skip vmstate (faster, smaller)
PveQemuSnapshotCreateOptions quickOptions = PveQemuSnapshotCreateOptions.builder()
        .description("Quick checkpoint")
        .vmstate(false)
        .build();

// For important backups - include vmstate
PveQemuSnapshotCreateOptions fullOptions = PveQemuSnapshotCreateOptions.builder()
        .description("Full backup with memory state")
        .vmstate(true)
        .build();
```

## Next Steps

- [VM Management](VM-Management) - Complete VM operations guide
- [Task Handling](Task-Handling) - Working with asynchronous tasks
- [Error Handling](Error-Handling) - Exception handling

