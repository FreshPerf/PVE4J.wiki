# Cluster Operations

This guide covers cluster-wide operations in Proxmox4J.

## Table of Contents

- [Cluster Information](#cluster-information)
- [Cluster Resources](#cluster-resources)
- [Resource Filtering](#resource-filtering)
- [VMID Management](#vmid-management)
- [Best Practices](#best-practices)

## Cluster Information

### Get Cluster Index

```java
import fr.freshperf.proxmox4j.entities.cluster.PveClusterIndex;
import java.util.List;

try {
    List<PveClusterIndex> index = proxmox.getCluster()
            .getIndex()
            .execute();
    
    for (PveClusterIndex item : index) {
        System.out.println("Available endpoint: " + item);
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Get Cluster Status

```java
import fr.freshperf.proxmox4j.entities.cluster.PveClusterStatus;
import java.util.List;

try {
    List<PveClusterStatus> status = proxmox.getCluster()
            .getStatus()
            .execute();
    
    for (PveClusterStatus member : status) {
        System.out.println("Name: " + member.getName());
        System.out.println("Type: " + member.getType());
        System.out.println("Status: " + member.getOnline());
        System.out.println("---");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Cluster Resources

### List All Resources

```java
import fr.freshperf.proxmox4j.entities.cluster.resources.PveClusterResources;
import java.util.List;

try {
    List<PveClusterResources> resources = proxmox.getCluster()
            .getResources()
            .execute();
    
    for (PveClusterResources resource : resources) {
        System.out.println("Type: " + resource.getType());
        System.out.println("ID: " + resource.getId());
        System.out.println("Status: " + resource.getStatus());
        
        if (resource.getVmid() != null) {
            System.out.println("VMID: " + resource.getVmid());
            System.out.println("Name: " + resource.getName());
        }
        
        if (resource.getNode() != null) {
            System.out.println("Node: " + resource.getNode());
        }
        
        System.out.println("---");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Resource Filtering

### Filter by Type: Virtual Machines

```java
try {
    List<PveClusterResources> vms = proxmox.getCluster()
            .getResources("vm")
            .execute();
    
    System.out.println("Total VMs: " + vms.size());
    
    for (PveClusterResources vm : vms) {
        System.out.printf("VMID: %d, Name: %s, Node: %s, Status: %s%n",
                vm.getVmid(), vm.getName(), vm.getNode(), vm.getStatus());
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Filter by Type: Nodes

```java
try {
    List<PveClusterResources> nodes = proxmox.getCluster()
            .getResources("node")
            .execute();
    
    System.out.println("Cluster Nodes: " + nodes.size());
    
    for (PveClusterResources node : nodes) {
        System.out.println("Node: " + node.getNode());
        System.out.println("Status: " + node.getStatus());
        System.out.println("CPU: " + node.getCpu());
        System.out.println("Memory: " + node.getMem() + " / " + node.getMaxmem());
        System.out.println("---");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Filter by Type: Storage

```java
try {
    List<PveClusterResources> storage = proxmox.getCluster()
            .getResources("storage")
            .execute();
    
    System.out.println("Storage Pools: " + storage.size());
    
    for (PveClusterResources pool : storage) {
        System.out.println("Storage: " + pool.getStorage());
        System.out.println("Node: " + pool.getNode());
        System.out.println("Status: " + pool.getStatus());
        
        if (pool.getDisk() != null && pool.getMaxdisk() != null) {
            double usage = (double) pool.getDisk() / pool.getMaxdisk() * 100;
            System.out.printf("Usage: %.2f%%%n", usage);
        }
        
        System.out.println("---");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## VMID Management

### Get Next Available VMID

```java
try {
    Integer nextId = proxmox.getCluster()
            .getNextId()
            .execute();
    
    System.out.println("Next available VMID: " + nextId);
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Use Next VMID for VM Creation

```java
try {
    Integer vmid = proxmox.getCluster().getNextId().execute();
    
    System.out.println("Creating VM with VMID: " + vmid);
    
    // Use the VMID for VM creation operations
    // (VM creation methods to be implemented)
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Resource Monitoring

### Cluster-Wide Resource Overview

```java
public class ClusterMonitor {
    
    public void printClusterOverview(Proxmox proxmox) {
        try {
            List<PveClusterResources> resources = proxmox.getCluster()
                    .getResources()
                    .execute();
            
            Map<String, Integer> typeCounts = new HashMap<>();
            
            for (PveClusterResources resource : resources) {
                String type = resource.getType();
                typeCounts.put(type, typeCounts.getOrDefault(type, 0) + 1);
            }
            
            System.out.println("=== Cluster Overview ===");
            typeCounts.forEach((type, count) -> 
                    System.out.println(type + ": " + count));
            
        } catch (ProxmoxAPIError | InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

### Find Resources by Criteria

```java
public List<PveClusterResources> findRunningVMs(Proxmox proxmox) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveClusterResources> allVMs = proxmox.getCluster()
            .getResources("vm")
            .execute();
    
    return allVMs.stream()
            .filter(vm -> "running".equals(vm.getStatus()))
            .collect(Collectors.toList());
}

public List<PveClusterResources> findVMsByNode(Proxmox proxmox, String nodeName) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveClusterResources> allVMs = proxmox.getCluster()
            .getResources("vm")
            .execute();
    
    return allVMs.stream()
            .filter(vm -> nodeName.equals(vm.getNode()))
            .collect(Collectors.toList());
}
```

### Calculate Cluster Statistics

```java
public class ClusterStats {
    
    public void printClusterStats(Proxmox proxmox) {
        try {
            List<PveClusterResources> vms = proxmox.getCluster()
                    .getResources("vm")
                    .execute();
            
            long runningVMs = vms.stream()
                    .filter(vm -> "running".equals(vm.getStatus()))
                    .count();
            
            long stoppedVMs = vms.stream()
                    .filter(vm -> "stopped".equals(vm.getStatus()))
                    .count();
            
            System.out.println("=== VM Statistics ===");
            System.out.println("Total VMs: " + vms.size());
            System.out.println("Running: " + runningVMs);
            System.out.println("Stopped: " + stoppedVMs);
            
            // Node statistics
            List<PveClusterResources> nodes = proxmox.getCluster()
                    .getResources("node")
                    .execute();
            
            System.out.println("\n=== Node Statistics ===");
            for (PveClusterResources node : nodes) {
                System.out.println("Node: " + node.getNode());
                
                if (node.getCpu() != null) {
                    System.out.printf("  CPU Usage: %.2f%%%n", node.getCpu() * 100);
                }
                
                if (node.getMem() != null && node.getMaxmem() != null) {
                    double memUsage = (double) node.getMem() / node.getMaxmem() * 100;
                    System.out.printf("  Memory Usage: %.2f%%%n", memUsage);
                }
            }
            
        } catch (ProxmoxAPIError | InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

## Cluster Health Monitoring

### Check Cluster Health

```java
public boolean isClusterHealthy(Proxmox proxmox) {
    try {
        List<PveClusterStatus> status = proxmox.getCluster()
                .getStatus()
                .execute();
        
        long onlineNodes = status.stream()
                .filter(member -> Boolean.TRUE.equals(member.getOnline()))
                .count();
        
        System.out.println("Online nodes: " + onlineNodes + "/" + status.size());
        
        return onlineNodes == status.size();
        
    } catch (Exception e) {
        System.err.println("Failed to check cluster health: " + e.getMessage());
        return false;
    }
}
```

### Monitor Resource Utilization

```java
public void monitorResourceUtilization(Proxmox proxmox) {
    try {
        List<PveClusterResources> nodes = proxmox.getCluster()
                .getResources("node")
                .execute();
        
        for (PveClusterResources node : nodes) {
            System.out.println("Node: " + node.getNode());
            
            if (node.getCpu() != null) {
                double cpuPercent = node.getCpu() * 100;
                System.out.printf("  CPU: %.2f%%%n", cpuPercent);
                
                if (cpuPercent > 80) {
                    System.err.println("  WARNING: High CPU usage!");
                }
            }
            
            if (node.getMem() != null && node.getMaxmem() != null) {
                double memPercent = (double) node.getMem() / node.getMaxmem() * 100;
                System.out.printf("  Memory: %.2f%%%n", memPercent);
                
                if (memPercent > 90) {
                    System.err.println("  WARNING: High memory usage!");
                }
            }
        }
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        e.printStackTrace();
    }
}
```

## Load Balancing

### Find Node with Lowest Load

```java
public String findLeastLoadedNode(Proxmox proxmox) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveClusterResources> nodes = proxmox.getCluster()
            .getResources("node")
            .execute();
    
    return nodes.stream()
            .filter(node -> "online".equals(node.getStatus()))
            .min(Comparator.comparingDouble(node -> {
                if (node.getCpu() != null) {
                    return node.getCpu();
                }
                return Double.MAX_VALUE;
            }))
            .map(PveClusterResources::getNode)
            .orElse(null);
}
```

### Distribute VMs Across Nodes

```java
public Map<String, Integer> getVMDistribution(Proxmox proxmox) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveClusterResources> vms = proxmox.getCluster()
            .getResources("vm")
            .execute();
    
    Map<String, Integer> distribution = new HashMap<>();
    
    for (PveClusterResources vm : vms) {
        String node = vm.getNode();
        if (node != null) {
            distribution.put(node, distribution.getOrDefault(node, 0) + 1);
        }
    }
    
    System.out.println("=== VM Distribution ===");
    distribution.forEach((node, count) -> 
            System.out.println(node + ": " + count + " VMs"));
    
    return distribution;
}
```

## Best Practices

### 1. Cache Cluster Information

For frequently accessed data, consider caching:

```java
public class ClusterCache {
    private List<PveClusterResources> cachedResources;
    private long lastUpdate;
    private static final long CACHE_DURATION = 30000; // 30 seconds
    
    public List<PveClusterResources> getResources(Proxmox proxmox) 
            throws ProxmoxAPIError, InterruptedException {
        
        long now = System.currentTimeMillis();
        
        if (cachedResources == null || (now - lastUpdate) > CACHE_DURATION) {
            cachedResources = proxmox.getCluster().getResources().execute();
            lastUpdate = now;
        }
        
        return new ArrayList<>(cachedResources);
    }
}
```

### 2. Handle Cluster-Wide Operations Carefully

```java
public void stopAllVMs(Proxmox proxmox) {
    try {
        List<PveClusterResources> vms = proxmox.getCluster()
                .getResources("vm")
                .execute();
        
        List<PveClusterResources> runningVMs = vms.stream()
                .filter(vm -> "running".equals(vm.getStatus()))
                .collect(Collectors.toList());
        
        System.out.println("Found " + runningVMs.size() + " running VMs");
        System.out.println("Are you sure you want to stop all VMs? (This is a destructive operation)");
        
        // Add confirmation logic here
        
        for (PveClusterResources vm : runningVMs) {
            try {
                proxmox.getNodes()
                        .get(vm.getNode())
                        .getQemu()
                        .get(vm.getVmid())
                        .shutdown()
                        .execute();
                
                System.out.println("Stopped VM " + vm.getVmid());
                
                // Add delay to avoid overwhelming the cluster
                Thread.sleep(2000);
                
            } catch (Exception e) {
                System.err.println("Failed to stop VM " + vm.getVmid() + ": " + e.getMessage());
            }
        }
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        e.printStackTrace();
    }
}
```

### 3. Monitor Cluster Health Regularly

```java
public class ClusterHealthMonitor implements Runnable {
    private final Proxmox proxmox;
    private final long interval;
    
    public ClusterHealthMonitor(Proxmox proxmox, long intervalMillis) {
        this.proxmox = proxmox;
        this.interval = intervalMillis;
    }
    
    @Override
    public void run() {
        while (!Thread.currentThread().isInterrupted()) {
            try {
                checkHealth();
                Thread.sleep(interval);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }
    }
    
    private void checkHealth() {
        try {
            List<PveClusterStatus> status = proxmox.getCluster()
                    .getStatus()
                    .execute();
            
            for (PveClusterStatus member : status) {
                if (!Boolean.TRUE.equals(member.getOnline())) {
                    System.err.println("ALERT: Node " + member.getName() + " is offline!");
                }
            }
            
        } catch (Exception e) {
            System.err.println("Health check failed: " + e.getMessage());
        }
    }
}
```

### 4. Use Resource Filtering

Always filter resources when possible to reduce data transfer:

```java
// Good - filtered
List<PveClusterResources> vms = proxmox.getCluster()
        .getResources("vm")
        .execute();

// Less efficient - unfiltered
List<PveClusterResources> all = proxmox.getCluster()
        .getResources()
        .execute();
List<PveClusterResources> vms = all.stream()
        .filter(r -> "qemu".equals(r.getType()) || "lxc".equals(r.getType()))
        .collect(Collectors.toList());
```

## Next Steps

- [Node Management](Node-Management) - Node-specific operations
- [VM Management](VM-Management) - Virtual machine management
- [Container Management](Container-Management) - LXC containers
- [Storage Management](Storage-Management) - Storage operations

