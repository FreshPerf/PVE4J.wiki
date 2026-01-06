# Container Management

This guide covers LXC container management using Proxmox4J.

## Table of Contents

- [Listing Containers](#listing-containers)
- [Container Information](#container-information)
- [Lifecycle Operations](#lifecycle-operations)
- [Container Configuration](#container-configuration)
- [Best Practices](#best-practices)

## Listing Containers

### List Containers on a Specific Node

```java
import fr.freshperf.proxmox4j.entities.nodes.node.lxc.PveLxcIndex;
import java.util.List;

try {
    List<PveLxcIndex> containers = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .getIndex()
            .execute();
    
    for (PveLxcIndex container : containers) {
        System.out.printf("VMID: %d, Name: %s, Status: %s%n",
                container.getVmid(), container.getName(), container.getStatus());
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### List All Containers in Cluster

```java
import fr.freshperf.proxmox4j.entities.cluster.resources.PveClusterResources;
import java.util.List;

try {
    // Filter for LXC containers (type "lxc")
    List<PveClusterResources> resources = proxmox.getCluster()
            .getResources()
            .execute();
    
    for (PveClusterResources resource : resources) {
        if ("lxc".equals(resource.getType())) {
            System.out.printf("VMID: %d, Name: %s, Node: %s, Status: %s%n",
                    resource.getVmid(), resource.getName(), 
                    resource.getNode(), resource.getStatus());
        }
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Container Information

### Get Container Status

```java
import fr.freshperf.proxmox4j.entities.nodes.node.lxc.PveLxcStatus;

try {
    PveLxcStatus status = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .getStatus()
            .execute();
    
    System.out.println("Status: " + status.getStatus());
    System.out.println("CPU Usage: " + status.getCpu());
    System.out.println("Memory: " + status.getMem() + " / " + status.getMaxmem());
    System.out.println("Swap: " + status.getSwap() + " / " + status.getMaxswap());
    System.out.println("Disk: " + status.getDisk() + " / " + status.getMaxdisk());
    System.out.println("Uptime: " + status.getUptime() + " seconds");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Get Container Configuration

```java
import fr.freshperf.proxmox4j.entities.nodes.node.lxc.PveLxcConfig;

try {
    PveLxcConfig config = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .getConfig()
            .execute();
    
    System.out.println("Hostname: " + config.getHostname());
    System.out.println("Memory: " + config.getMemory());
    System.out.println("Swap: " + config.getSwap());
    System.out.println("Cores: " + config.getCores());
    System.out.println("Rootfs: " + config.getRootfs());
    System.out.println("OS Type: " + config.getOstype());
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Lifecycle Operations

### Start a Container

```java
import com.google.gson.JsonObject;

try {
    JsonObject result = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .start()
            .execute();
    
    System.out.println("Container start initiated");
    System.out.println("Response: " + result);
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Stop a Container

```java
try {
    JsonObject result = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .stop()
            .execute();
    
    System.out.println("Container stopped");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Shutdown a Container (Graceful)

```java
try {
    JsonObject result = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .shutdown()
            .execute();
    
    System.out.println("Container shutdown initiated");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Reboot a Container

```java
try {
    JsonObject result = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .reboot()
            .execute();
    
    System.out.println("Container rebooting");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Suspend a Container

```java
try {
    JsonObject result = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .suspend()
            .execute();
    
    System.out.println("Container suspended");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Resume a Container

```java
try {
    JsonObject result = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .resume()
            .execute();
    
    System.out.println("Container resumed");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Delete a Container

```java
try {
    JsonObject result = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .delete()
            .execute();
    
    System.out.println("Container deleted");
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Container Configuration

### Check Status Before Operations

```java
try {
    PveLxcStatus status = proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(200)
            .getStatus()
            .execute();
    
    if ("stopped".equals(status.getStatus())) {
        // Start the container
        proxmox.getNodes()
                .get("pve-node-01")
                .getLxc()
                .get(200)
                .start()
                .execute();
        
        System.out.println("Container started");
    } else {
        System.out.println("Container is already running");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Working with Multiple Containers

### Start Multiple Containers

```java
import java.util.Arrays;
import java.util.List;

List<Integer> containerIds = Arrays.asList(200, 201, 202, 203);

for (int ctid : containerIds) {
    try {
        proxmox.getNodes()
                .get("pve-node-01")
                .getLxc()
                .get(ctid)
                .start()
                .execute();
        
        System.out.println("Container " + ctid + " started");
        
        // Wait a bit between starts to avoid overloading
        Thread.sleep(2000);
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        System.err.println("Failed to start container " + ctid + ": " + e.getMessage());
    }
}
```

### Monitor Container Status

```java
try {
    int ctid = 200;
    boolean running = false;
    int maxAttempts = 30;
    int attempt = 0;
    
    // Start the container
    proxmox.getNodes()
            .get("pve-node-01")
            .getLxc()
            .get(ctid)
            .start()
            .execute();
    
    System.out.println("Waiting for container to start...");
    
    while (!running && attempt < maxAttempts) {
        Thread.sleep(2000);
        
        PveLxcStatus status = proxmox.getNodes()
                .get("pve-node-01")
                .getLxc()
                .get(ctid)
                .getStatus()
                .execute();
        
        if ("running".equals(status.getStatus())) {
            running = true;
            System.out.println("Container is now running!");
        } else {
            System.out.println("Status: " + status.getStatus());
        }
        
        attempt++;
    }
    
    if (!running) {
        System.err.println("Container did not start within expected time");
    }
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Container vs VM Operations

### Key Differences

LXC containers in Proxmox4J currently return `JsonObject` for lifecycle operations instead of `PveTask` objects. This is because container operations typically complete quickly and don't require task monitoring.

**VM Operations** (with tasks):
```java
PveTask task = vm.start()
        .waitForCompletion(proxmox)
        .execute();
```

**Container Operations** (direct):
```java
JsonObject result = container.start().execute();
```

### When to Use Containers vs VMs

**Use LXC Containers when:**
- You need lightweight virtualization
- Running Linux-based workloads
- Resource efficiency is important
- Fast startup times are required

**Use QEMU VMs when:**
- You need full virtualization
- Running Windows or non-Linux OS
- Hardware emulation is required
- Complete isolation is necessary

## Best Practices

### 1. Graceful Shutdown

Always prefer `shutdown()` over `stop()`:

```java
// Good - graceful shutdown
container.shutdown().execute();

// Less ideal - forced stop
container.stop().execute();
```

### 2. Validate Container ID

```java
int ctid = 200;
if (ctid < 100) {
    throw new IllegalArgumentException("Container ID must be >= 100");
}
```

### 3. Check Status Before Operations

```java
PveLxcStatus status = container.getStatus().execute();

if ("running".equals(status.getStatus())) {
    System.out.println("Container is running");
    // Proceed with operations that require running state
} else {
    System.out.println("Container is not running, starting...");
    container.start().execute();
}
```

### 4. Handle Errors Appropriately

```java
try {
    container.start().execute();
} catch (ProxmoxAPIError e) {
    if (e.getStatusCode() == 500 && e.getResponseBody().contains("already running")) {
        System.out.println("Container is already running");
    } else {
        System.err.println("Failed to start container: " + e.getMessage());
        throw e;
    }
} catch (InterruptedException e) {
    System.err.println("Operation interrupted");
    Thread.currentThread().interrupt();
}
```

### 5. Resource Monitoring

```java
PveLxcStatus status = container.getStatus().execute();

double cpuUsage = status.getCpu() * 100;
double memoryUsage = (double) status.getMem() / status.getMaxmem() * 100;

System.out.printf("CPU: %.2f%%%n", cpuUsage);
System.out.printf("Memory: %.2f%%%n", memoryUsage);

if (memoryUsage > 90) {
    System.err.println("WARNING: Container memory usage is high!");
}
```

## Common Use Cases

### Automated Container Management

```java
public class ContainerManager {
    private final Proxmox proxmox;
    private final String nodeName;
    
    public ContainerManager(Proxmox proxmox, String nodeName) {
        this.proxmox = proxmox;
        this.nodeName = nodeName;
    }
    
    public void ensureRunning(int ctid) throws ProxmoxAPIError, InterruptedException {
        PveLxcStatus status = proxmox.getNodes()
                .get(nodeName)
                .getLxc()
                .get(ctid)
                .getStatus()
                .execute();
        
        if (!"running".equals(status.getStatus())) {
            proxmox.getNodes()
                    .get(nodeName)
                    .getLxc()
                    .get(ctid)
                    .start()
                    .execute();
            
            System.out.println("Container " + ctid + " started");
        }
    }
    
    public void ensureStopped(int ctid) throws ProxmoxAPIError, InterruptedException {
        PveLxcStatus status = proxmox.getNodes()
                .get(nodeName)
                .getLxc()
                .get(ctid)
                .getStatus()
                .execute();
        
        if ("running".equals(status.getStatus())) {
            proxmox.getNodes()
                    .get(nodeName)
                    .getLxc()
                    .get(ctid)
                    .shutdown()
                    .execute();
            
            System.out.println("Container " + ctid + " shutdown initiated");
        }
    }
}
```

### Container Health Check

```java
public boolean isContainerHealthy(int ctid) {
    try {
        PveLxcStatus status = proxmox.getNodes()
                .get("pve-node-01")
                .getLxc()
                .get(ctid)
                .getStatus()
                .execute();
        
        boolean isRunning = "running".equals(status.getStatus());
        boolean memoryOk = (double) status.getMem() / status.getMaxmem() < 0.9;
        boolean diskOk = (double) status.getDisk() / status.getMaxdisk() < 0.9;
        
        return isRunning && memoryOk && diskOk;
    } catch (Exception e) {
        return false;
    }
}
```

## Limitations

Current limitations in the LXC implementation:

1. Container creation is not yet implemented
2. Configuration updates are not yet available
3. Snapshot operations are not yet supported
4. Backup/restore operations are planned

These features are planned for future releases. Check the [GitHub repository](https://github.com/FreshPerf/Proxmox4J) for updates.

## Next Steps

- [VM Management](VM-Management.md) - QEMU VM operations
- [Cluster Operations](Cluster-Operations.md) - Cluster-wide management
- [Storage Management](Storage-Management.md) - Storage operations
- [Node Management](Node-Management.md) - Node-specific operations

