# Storage Management

This guide covers storage management operations in Proxmox4J.

## Table of Contents

- [Listing Storage](#listing-storage)
- [Storage Information](#storage-information)
- [Storage Content](#storage-content)
- [Storage Statistics](#storage-statistics)
- [Best Practices](#best-practices)

## Listing Storage

### List Storage on a Specific Node

```java
import fr.freshperf.proxmox4j.entities.nodes.node.storage.PveStorageIndex;
import java.util.List;

try {
    List<PveStorageIndex> storage = proxmox.getNodes()
            .get("pve-node-01")
            .getStorage()
            .getIndex()
            .execute();
    
    for (PveStorageIndex pool : storage) {
        System.out.println("Storage: " + pool.getStorage());
        System.out.println("Type: " + pool.getType());
        System.out.println("Content: " + pool.getContent());
        System.out.println("Active: " + pool.getActive());
        System.out.println("---");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### List All Storage in Cluster

```java
import fr.freshperf.proxmox4j.entities.cluster.resources.PveClusterResources;
import java.util.List;

try {
    List<PveClusterResources> storage = proxmox.getCluster()
            .getResources("storage")
            .execute();
    
    for (PveClusterResources pool : storage) {
        System.out.println("Storage: " + pool.getStorage());
        System.out.println("Node: " + pool.getNode());
        System.out.println("Status: " + pool.getStatus());
        
        if (pool.getDisk() != null && pool.getMaxdisk() != null) {
            long usedGB = pool.getDisk() / (1024 * 1024 * 1024);
            long totalGB = pool.getMaxdisk() / (1024 * 1024 * 1024);
            double usage = (double) pool.getDisk() / pool.getMaxdisk() * 100;
            
            System.out.printf("Usage: %d GB / %d GB (%.2f%%)%n", usedGB, totalGB, usage);
        }
        
        System.out.println("---");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Storage Information

### Get Storage Status

```java
import fr.freshperf.proxmox4j.entities.nodes.node.storage.PveStorageStatus;

try {
    PveStorageStatus status = proxmox.getNodes()
            .get("pve-node-01")
            .getStorage()
            .get("local-lvm")
            .getStatus()
            .execute();
    
    System.out.println("Storage: " + status.getStorage());
    System.out.println("Type: " + status.getType());
    System.out.println("Total: " + status.getTotal() + " bytes");
    System.out.println("Used: " + status.getUsed() + " bytes");
    System.out.println("Available: " + status.getAvail() + " bytes");
    System.out.println("Active: " + status.getActive());
    System.out.println("Content: " + status.getContent());
    
    if (status.getTotal() != null && status.getUsed() != null) {
        double usage = (double) status.getUsed() / status.getTotal() * 100;
        System.out.printf("Usage: %.2f%%%n", usage);
    }
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Get Storage Content

```java
import fr.freshperf.proxmox4j.entities.nodes.node.storage.PveStorageContent;
import java.util.List;

try {
    List<PveStorageContent> content = proxmox.getNodes()
            .get("pve-node-01")
            .getStorage()
            .get("local-lvm")
            .getContent()
            .execute();
    
    System.out.println("Storage Content:");
    
    for (PveStorageContent item : content) {
        System.out.println("Volume ID: " + item.getVolid());
        System.out.println("Content Type: " + item.getContent());
        System.out.println("Format: " + item.getFormat());
        System.out.println("Size: " + item.getSize() + " bytes");
        
        if (item.getVmid() != null) {
            System.out.println("VMID: " + item.getVmid());
        }
        
        System.out.println("---");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Storage Statistics

### Get RRD Statistics

```java
import fr.freshperf.proxmox4j.entities.nodes.node.storage.PveStorageRrd;

try {
    PveStorageRrd rrd = proxmox.getNodes()
            .get("pve-node-01")
            .getStorage()
            .get("local-lvm")
            .getRrd()
            .execute();
    
    System.out.println("Storage RRD Statistics retrieved");
    // RRD data contains time-series statistics for graphing
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Storage Operations

### Check Storage Availability

```java
public boolean isStorageAvailable(Proxmox proxmox, String node, String storage) {
    try {
        PveStorageStatus status = proxmox.getNodes()
                .get(node)
                .getStorage()
                .get(storage)
                .getStatus()
                .execute();
        
        return Boolean.TRUE.equals(status.getActive());
        
    } catch (Exception e) {
        System.err.println("Failed to check storage availability: " + e.getMessage());
        return false;
    }
}
```

### Find Storage by Type

```java
public List<PveStorageIndex> findStorageByType(Proxmox proxmox, String node, String type) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveStorageIndex> allStorage = proxmox.getNodes()
            .get(node)
            .getStorage()
            .getIndex()
            .execute();
    
    return allStorage.stream()
            .filter(storage -> type.equals(storage.getType()))
            .collect(Collectors.toList());
}

// Usage
List<PveStorageIndex> lvmStorage = findStorageByType(proxmox, "pve-node-01", "lvm");
List<PveStorageIndex> nfsStorage = findStorageByType(proxmox, "pve-node-01", "nfs");
```

### Find Storage with Sufficient Space

```java
public String findStorageWithSpace(Proxmox proxmox, String node, long requiredBytes) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveStorageIndex> storage = proxmox.getNodes()
            .get(node)
            .getStorage()
            .getIndex()
            .execute();
    
    for (PveStorageIndex pool : storage) {
        if (!Boolean.TRUE.equals(pool.getActive())) {
            continue;
        }
        
        try {
            PveStorageStatus status = proxmox.getNodes()
                    .get(node)
                    .getStorage()
                    .get(pool.getStorage())
                    .getStatus()
                    .execute();
            
            if (status.getAvail() != null && status.getAvail() >= requiredBytes) {
                return pool.getStorage();
            }
            
        } catch (Exception e) {
            // Skip this storage on error
            continue;
        }
    }
    
    return null;
}
```

## Storage Monitoring

### Monitor Storage Usage

```java
public class StorageMonitor {
    
    public void monitorStorage(Proxmox proxmox, String node, String storage) {
        try {
            PveStorageStatus status = proxmox.getNodes()
                    .get(node)
                    .getStorage()
                    .get(storage)
                    .getStatus()
                    .execute();
            
            if (status.getTotal() != null && status.getUsed() != null) {
                double usagePercent = (double) status.getUsed() / status.getTotal() * 100;
                
                System.out.printf("Storage %s: %.2f%% used%n", storage, usagePercent);
                
                if (usagePercent > 90) {
                    System.err.println("CRITICAL: Storage usage above 90%!");
                } else if (usagePercent > 80) {
                    System.err.println("WARNING: Storage usage above 80%!");
                }
            }
            
        } catch (ProxmoxAPIError | InterruptedException e) {
            System.err.println("Failed to monitor storage: " + e.getMessage());
        }
    }
}
```

### List VM Disks on Storage

```java
public void listVMDisks(Proxmox proxmox, String node, String storage) {
    try {
        List<PveStorageContent> content = proxmox.getNodes()
                .get(node)
                .getStorage()
                .get(storage)
                .getContent()
                .execute();
        
        System.out.println("VM Disks on " + storage + ":");
        
        content.stream()
                .filter(item -> "images".equals(item.getContent()))
                .forEach(disk -> {
                    long sizeGB = disk.getSize() / (1024 * 1024 * 1024);
                    System.out.printf("  VMID %d: %s (%d GB)%n", 
                            disk.getVmid(), disk.getVolid(), sizeGB);
                });
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        e.printStackTrace();
    }
}
```

### Calculate Total Storage Usage by VM

```java
public Map<Integer, Long> calculateVMStorageUsage(Proxmox proxmox, String node, String storage) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveStorageContent> content = proxmox.getNodes()
            .get(node)
            .getStorage()
            .get(storage)
            .getContent()
            .execute();
    
    Map<Integer, Long> vmUsage = new HashMap<>();
    
    for (PveStorageContent item : content) {
        if (item.getVmid() != null && item.getSize() != null) {
            vmUsage.put(item.getVmid(), 
                    vmUsage.getOrDefault(item.getVmid(), 0L) + item.getSize());
        }
    }
    
    return vmUsage;
}
```

## Storage Report Generation

### Generate Storage Report

```java
public class StorageReporter {
    
    public void generateStorageReport(Proxmox proxmox, String node) {
        try {
            List<PveStorageIndex> storage = proxmox.getNodes()
                    .get(node)
                    .getStorage()
                    .getIndex()
                    .execute();
            
            System.out.println("=== Storage Report for " + node + " ===\n");
            
            for (PveStorageIndex pool : storage) {
                try {
                    PveStorageStatus status = proxmox.getNodes()
                            .get(node)
                            .getStorage()
                            .get(pool.getStorage())
                            .getStatus()
                            .execute();
                    
                    System.out.println("Storage: " + pool.getStorage());
                    System.out.println("Type: " + pool.getType());
                    System.out.println("Active: " + pool.getActive());
                    
                    if (status.getTotal() != null) {
                        long totalGB = status.getTotal() / (1024 * 1024 * 1024);
                        long usedGB = status.getUsed() / (1024 * 1024 * 1024);
                        long availGB = status.getAvail() / (1024 * 1024 * 1024);
                        double usage = (double) status.getUsed() / status.getTotal() * 100;
                        
                        System.out.println("Total: " + totalGB + " GB");
                        System.out.println("Used: " + usedGB + " GB");
                        System.out.println("Available: " + availGB + " GB");
                        System.out.printf("Usage: %.2f%%%n", usage);
                    }
                    
                    System.out.println("---\n");
                    
                } catch (Exception e) {
                    System.err.println("Failed to get status for " + pool.getStorage());
                }
            }
            
        } catch (ProxmoxAPIError | InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

## Common Storage Types

### Local Storage

```java
// Local directory storage
// Type: "dir"
// Common uses: ISO images, container templates, backups

// Local LVM storage
// Type: "lvm" or "lvmthin"
// Common uses: VM disks, high-performance storage
```

### Network Storage

```java
// NFS storage
// Type: "nfs"
// Common uses: Shared storage across nodes

// CIFS/SMB storage
// Type: "cifs"
// Common uses: Windows file shares

// GlusterFS
// Type: "glusterfs"
// Common uses: Distributed storage

// Ceph RBD
// Type: "rbd"
// Common uses: Distributed block storage
```

## Best Practices

### 1. Monitor Storage Usage Regularly

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);

scheduler.scheduleAtFixedRate(() -> {
    try {
        List<PveStorageIndex> storage = proxmox.getNodes()
                .get("pve-node-01")
                .getStorage()
                .getIndex()
                .execute();
        
        for (PveStorageIndex pool : storage) {
            PveStorageStatus status = proxmox.getNodes()
                    .get("pve-node-01")
                    .getStorage()
                    .get(pool.getStorage())
                    .getStatus()
                    .execute();
            
            if (status.getTotal() != null && status.getUsed() != null) {
                double usage = (double) status.getUsed() / status.getTotal() * 100;
                
                if (usage > 90) {
                    System.err.println("ALERT: Storage " + pool.getStorage() + 
                            " is " + String.format("%.2f", usage) + "% full");
                }
            }
        }
    } catch (Exception e) {
        System.err.println("Storage monitoring failed: " + e.getMessage());
    }
}, 0, 5, TimeUnit.MINUTES);
```

### 2. Choose Appropriate Storage for Workload

```java
public String selectStorageForVM(Proxmox proxmox, String node, boolean highPerformance) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveStorageIndex> storage = proxmox.getNodes()
            .get(node)
            .getStorage()
            .getIndex()
            .execute();
    
    if (highPerformance) {
        // Prefer local LVM for high performance
        return storage.stream()
                .filter(s -> "lvmthin".equals(s.getType()) || "lvm".equals(s.getType()))
                .filter(s -> Boolean.TRUE.equals(s.getActive()))
                .findFirst()
                .map(PveStorageIndex::getStorage)
                .orElse(null);
    } else {
        // Use any available storage
        return storage.stream()
                .filter(s -> Boolean.TRUE.equals(s.getActive()))
                .findFirst()
                .map(PveStorageIndex::getStorage)
                .orElse(null);
    }
}
```

### 3. Verify Storage Before Operations

```java
public void createVMWithStorageCheck(Proxmox proxmox, String node, String storage, long diskSize) {
    try {
        PveStorageStatus status = proxmox.getNodes()
                .get(node)
                .getStorage()
                .get(storage)
                .getStatus()
                .execute();
        
        if (status.getAvail() == null || status.getAvail() < diskSize) {
            throw new IllegalStateException("Insufficient storage space");
        }
        
        if (!Boolean.TRUE.equals(status.getActive())) {
            throw new IllegalStateException("Storage is not active");
        }
        
        // Proceed with VM creation
        System.out.println("Storage check passed, creating VM...");
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        System.err.println("Storage check failed: " + e.getMessage());
    }
}
```

### 4. Handle Storage Errors Gracefully

```java
public PveStorageStatus getStorageStatusSafely(Proxmox proxmox, String node, String storage) {
    try {
        return proxmox.getNodes()
                .get(node)
                .getStorage()
                .get(storage)
                .getStatus()
                .execute();
                
    } catch (ProxmoxAPIError e) {
        if (e.getStatusCode() == 500) {
            System.err.println("Storage " + storage + " is not accessible");
        } else {
            System.err.println("Failed to get storage status: " + e.getMessage());
        }
        return null;
        
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        return null;
    }
}
```

### 5. Cache Storage Information

```java
public class StorageCache {
    private final Map<String, PveStorageStatus> cache = new ConcurrentHashMap<>();
    private final Map<String, Long> timestamps = new ConcurrentHashMap<>();
    private static final long CACHE_DURATION = 60000; // 1 minute
    
    public PveStorageStatus getStatus(Proxmox proxmox, String node, String storage) 
            throws ProxmoxAPIError, InterruptedException {
        
        String key = node + ":" + storage;
        long now = System.currentTimeMillis();
        
        PveStorageStatus cached = cache.get(key);
        Long timestamp = timestamps.get(key);
        
        if (cached != null && timestamp != null && (now - timestamp) < CACHE_DURATION) {
            return cached;
        }
        
        PveStorageStatus status = proxmox.getNodes()
                .get(node)
                .getStorage()
                .get(storage)
                .getStatus()
                .execute();
        
        cache.put(key, status);
        timestamps.put(key, now);
        
        return status;
    }
}
```

## Limitations

Current limitations in storage management:

1. Storage creation/deletion not yet implemented
2. Storage configuration updates not available
3. Some storage type-specific operations pending

These features are planned for future releases.

## Next Steps

- [Cluster Operations](Cluster-Operations) - Cluster-wide storage view
- [VM Management](VM-Management) - VM disk operations
- [Node Management](Node-Management) - Node storage operations

