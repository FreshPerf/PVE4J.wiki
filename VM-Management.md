# VM Management

This guide covers comprehensive QEMU virtual machine management using PVE4J.

## Table of Contents

- [Listing VMs](#listing-vms)
- [VM Information](#vm-information)
- [Lifecycle Operations](#lifecycle-operations)
- [VM Configuration](#vm-configuration)
- [Cloning VMs](#cloning-vms)
- [Disk Management](#disk-management)
- [VNC Access](#vnc-access)
- [Snapshots](#snapshots)

## Listing VMs

### List VMs on a Specific Node

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuIndex;
import java.util.List;

try {
    List<PveQemuIndex> vms = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .getIndex()
            .execute();
    
    for (PveQemuIndex vm : vms) {
        System.out.printf("VMID: %d, Name: %s, Status: %s%n",
                vm.getVmid(), vm.getName(), vm.getStatus());
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### List All VMs in Cluster

```java
import fr.freshperf.pve4j.entities.cluster.resources.PveClusterResources;
import java.util.List;

try {
    List<PveClusterResources> vms = proxmox.getCluster()
            .getResources("vm")
            .execute();
    
    for (PveClusterResources vm : vms) {
        System.out.printf("VMID: %d, Name: %s, Node: %s, Status: %s%n",
                vm.getVmid(), vm.getName(), vm.getNode(), vm.getStatus());
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## VM Information

### Get VM Status

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuStatus;

try {
    PveQemuStatus status = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getStatus()
            .execute();
    
    System.out.println("Status: " + status.getStatus());
    System.out.println("CPU Usage: " + status.getCpu());
    System.out.println("Memory: " + status.getMem() + " / " + status.getMaxmem());
    System.out.println("Disk Read: " + status.getDiskread());
    System.out.println("Disk Write: " + status.getDiskwrite());
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Get VM Configuration

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuConfig;

try {
    PveQemuConfig config = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getConfig()
            .execute();
    
    System.out.println("Name: " + config.getName());
    System.out.println("Memory: " + config.getMemory());
    System.out.println("Cores: " + config.getCores());
    System.out.println("Sockets: " + config.getSockets());
    System.out.println("Boot Order: " + config.getBoot());
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Lifecycle Operations

### Start a VM

```java
import fr.freshperf.pve4j.entities.PveTask;

try {
    // Simple start
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .start()
            .execute();
    
    System.out.println("Start task created: " + task.getUpid());
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Start and Wait for Completion

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .start()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM started successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    System.err.println("Failed to start VM: " + e.getMessage());
}
```

### Stop a VM

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .stop()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM stopped successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Shutdown a VM (Graceful)

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .shutdown()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM shutdown successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Reboot a VM

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .reboot()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM rebooted successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Reset a VM (Hard Reset)

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .reset()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM reset successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Suspend a VM

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .suspend()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM suspended successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Resume a VM

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .resume()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM resumed successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Delete a VM

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .delete()
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM deleted successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## VM Configuration

### Update VM Configuration (Asynchronous)

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuConfigUpdateOptions;

try {
    PveQemuConfigUpdateOptions options = PveQemuConfigUpdateOptions.builder()
            .memory(4096)
            .cores(4)
            .description("Updated via PVE4J")
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .updateConfig(options)
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM configuration updated!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Update VM Configuration (Synchronous)

```java
try {
    PveQemuConfigUpdateOptions options = PveQemuConfigUpdateOptions.builder()
            .memory(2048)
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .updateConfigSync(options)
            .execute();
    
    System.out.println("VM configuration updated synchronously!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Cloning VMs

### Simple Clone

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(9000)  // Template VMID
            .cloneVm(100)  // New VMID
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM cloned successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Clone with Options

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuCloneOptions;

try {
    PveQemuCloneOptions options = PveQemuCloneOptions.builder()
            .name("web-server-01")
            .description("Web server cloned from template")
            .full(true)  // Full clone instead of linked clone
            .storage("local-lvm")  // Target storage
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(9000)
            .cloneVm(100, options)
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("VM cloned with custom options!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Clone with Asynchronous Callback

```java
try {
    PveQemuCloneOptions options = PveQemuCloneOptions.builder()
            .name("app-server-01")
            .description("Application server")
            .build();
    
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(9000)
            .cloneVm(100, options)
            .onCompletion(status -> {
                if (status.isSuccessful()) {
                    System.out.println("Clone completed successfully!");
                    System.out.println("Exit status: " + status.getExitstatus());
                } else {
                    System.err.println("Clone failed: " + status.getExitstatus());
                }
            }, proxmox)
            .execute();
    
    System.out.println("Clone task submitted, continuing...");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Disk Management

### Resize a Disk

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .resize("scsi0", "+10G")  // Increase by 10GB
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Disk resized successfully!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Resize with Absolute Size

```java
try {
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .resize("scsi0", "50G")  // Set to 50GB total
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Disk set to 50GB!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Resize with Options

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuResizeOptions;

try {
    PveQemuResizeOptions options = PveQemuResizeOptions.builder()
            .skiplock(true)
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .resize("scsi0", "+20G", options)
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Disk resized with options!");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## VNC Access

### Get VNC Proxy Information

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuVmVncProxy;

try {
    PveQemuVmVncProxy vnc = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getVnc()
            .getVncProxy()
            .execute();
    
    System.out.println("VNC Port: " + vnc.getPort());
    System.out.println("VNC Ticket: " + vnc.getTicket());
    System.out.println("VNC User: " + vnc.getUser());
    System.out.println("VNC Certificate: " + vnc.getCert());
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Snapshots

For detailed snapshot management, see the [Snapshot Management](Snapshot-Management) guide.

### Quick Example - Create and List Snapshots

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.snapshot.PveQemuSnapshot;
import fr.freshperf.pve4j.entities.nodes.node.qemu.snapshot.PveQemuSnapshotCreateOptions;
import java.util.List;

try {
    // Create a snapshot
    PveQemuSnapshotCreateOptions options = PveQemuSnapshotCreateOptions.builder()
            .description("Pre-upgrade backup")
            .vmstate(false)
            .build();
    
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .create("backup-snap", options)
            .waitForCompletion(proxmox)
            .execute();
    
    // List all snapshots
    List<PveQemuSnapshot> snapshots = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .list()
            .execute();
    
    for (PveQemuSnapshot snap : snapshots) {
        System.out.println("Snapshot: " + snap.getName());
    }
    
    // Rollback to a snapshot
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .getSnapshots()
            .get("backup-snap")
            .rollback(true)  // Auto-start after rollback
            .waitForCompletion(proxmox)
            .execute();
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Best Practices

### 1. Always Handle Exceptions

```java
try {
    // VM operations
} catch (ProxmoxAPIError e) {
    System.err.println("API Error: " + e.getMessage());
    System.err.println("Status Code: " + e.getStatusCode());
    e.printStackTrace();
} catch (InterruptedException e) {
    System.err.println("Operation interrupted");
    Thread.currentThread().interrupt();
}
```

### 2. Use Graceful Shutdown

Prefer `shutdown()` over `stop()` when possible:

```java
// Good - graceful shutdown
vm.shutdown().waitForCompletion(proxmox).execute();

// Less ideal - forced stop
vm.stop().waitForCompletion(proxmox).execute();
```

### 3. Wait for Task Completion

For critical operations, always wait for completion:

```java
// Good
PveTask task = vm.start().waitForCompletion(proxmox).execute();

// Risky - task might still be running
PveTask task = vm.start().execute();
```

### 4. Validate VMID

```java
int vmid = 100;
if (vmid < 100) {
    throw new IllegalArgumentException("VMID must be >= 100");
}
```

### 5. Check VM Status Before Operations

```java
PveQemuStatus status = vm.getStatus().execute();
if ("stopped".equals(status.getStatus())) {
    vm.start().waitForCompletion(proxmox).execute();
} else {
    System.out.println("VM is already running");
}
```

## Next Steps

- [Snapshot Management](Snapshot-Management) - Complete snapshot guide
- [VM Configuration](VM-Configuration) - Advanced configuration options
- [VM Cloning](VM-Cloning) - Detailed cloning guide
- [Task Handling](Task-Handling) - Working with asynchronous tasks
- [Firewall Management](Firewall-Management) - VM firewall configuration

