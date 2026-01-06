# Node Management

This guide covers node-specific operations in Proxmox4J.

## Table of Contents

- [Listing Nodes](#listing-nodes)
- [Node Information](#node-information)
- [Node Resources](#node-resources)
- [Best Practices](#best-practices)

## Listing Nodes

### List All Nodes in Cluster

```java
import fr.freshperf.proxmox4j.entities.nodes.PveNodesIndex;
import java.util.List;

try {
    List<PveNodesIndex> nodes = proxmox.getNodes()
            .getIndex()
            .execute();
    
    for (PveNodesIndex node : nodes) {
        System.out.println("Node: " + node.getNode());
        System.out.println("Status: " + node.getStatus());
        System.out.println("CPU: " + node.getCpu());
        System.out.println("Memory: " + node.getMem() + " / " + node.getMaxmem());
        System.out.println("Uptime: " + node.getUptime());
        System.out.println("---");
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Node Information

### Get Node Status

```java
import fr.freshperf.proxmox4j.entities.nodes.node.PveNodeStatus;

try {
    PveNodeStatus status = proxmox.getNodes()
            .get("pve-node-01")
            .getStatus()
            .execute();
    
    System.out.println("CPU: " + status.getCpu());
    System.out.println("Memory Total: " + status.getMemory().getTotal());
    System.out.println("Memory Used: " + status.getMemory().getUsed());
    System.out.println("Memory Free: " + status.getMemory().getFree());
    System.out.println("Uptime: " + status.getUptime());
    System.out.println("Load Average: " + status.getLoadavg());
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Get Node Version

```java
import fr.freshperf.proxmox4j.entities.nodes.node.PveNodeVersion;

try {
    PveNodeVersion version = proxmox.getNodes()
            .get("pve-node-01")
            .getVersion()
            .execute();
    
    System.out.println("Proxmox Version: " + version.getVersion());
    System.out.println("Release: " + version.getRelease());
    System.out.println("Kernel: " + version.getKversion());
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Get Node Index

```java
import fr.freshperf.proxmox4j.entities.nodes.node.PveNodeIndex;
import java.util.List;

try {
    List<PveNodeIndex> index = proxmox.getNodes()
            .get("pve-node-01")
            .getIndex()
            .execute();
    
    for (PveNodeIndex item : index) {
        System.out.println("Available endpoint: " + item);
    }
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Node Resources

### Access Node Resources

```java
// Access QEMU VMs on a node
var qemu = proxmox.getNodes().get("pve-node-01").getQemu();

// Access LXC containers on a node
var lxc = proxmox.getNodes().get("pve-node-01").getLxc();

// Access storage on a node
var storage = proxmox.getNodes().get("pve-node-01").getStorage();
```

## Node Monitoring

### Monitor Node Health

```java
public class NodeHealthMonitor {
    
    public void checkNodeHealth(Proxmox proxmox, String nodeName) {
        try {
            PveNodeStatus status = proxmox.getNodes()
                    .get(nodeName)
                    .getStatus()
                    .execute();
            
            // Check CPU
            if (status.getCpu() != null) {
                double cpuPercent = status.getCpu() * 100;
                if (cpuPercent > 90) {
                    System.err.println("WARNING: Node " + nodeName + 
                            " CPU usage is high: " + String.format("%.2f%%", cpuPercent));
                }
            }
            
            // Check Memory
            if (status.getMemory() != null) {
                long total = status.getMemory().getTotal();
                long used = status.getMemory().getUsed();
                double memPercent = (double) used / total * 100;
                
                if (memPercent > 90) {
                    System.err.println("WARNING: Node " + nodeName + 
                            " memory usage is high: " + String.format("%.2f%%", memPercent));
                }
            }
            
            System.out.println("Node " + nodeName + " health check completed");
            
        } catch (ProxmoxAPIError | InterruptedException e) {
            System.err.println("Health check failed for node " + nodeName + ": " + e.getMessage());
        }
    }
}
```

### Generate Node Report

```java
public class NodeReporter {
    
    public void generateNodeReport(Proxmox proxmox) {
        try {
            List<PveNodesIndex> nodes = proxmox.getNodes()
                    .getIndex()
                    .execute();
            
            System.out.println("=== Node Report ===\n");
            
            for (PveNodesIndex node : nodes) {
                System.out.println("Node: " + node.getNode());
                System.out.println("Status: " + node.getStatus());
                
                if (node.getCpu() != null) {
                    System.out.printf("CPU: %.2f%%%n", node.getCpu() * 100);
                }
                
                if (node.getMem() != null && node.getMaxmem() != null) {
                    double memPercent = (double) node.getMem() / node.getMaxmem() * 100;
                    long memGB = node.getMem() / (1024 * 1024 * 1024);
                    long maxMemGB = node.getMaxmem() / (1024 * 1024 * 1024);
                    System.out.printf("Memory: %d GB / %d GB (%.2f%%)%n", 
                            memGB, maxMemGB, memPercent);
                }
                
                if (node.getUptime() != null) {
                    long days = node.getUptime() / 86400;
                    long hours = (node.getUptime() % 86400) / 3600;
                    System.out.printf("Uptime: %d days, %d hours%n", days, hours);
                }
                
                System.out.println("---\n");
            }
            
        } catch (ProxmoxAPIError | InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

## Best Practices

### 1. Check Node Availability

```java
public boolean isNodeOnline(Proxmox proxmox, String nodeName) {
    try {
        List<PveNodesIndex> nodes = proxmox.getNodes()
                .getIndex()
                .execute();
        
        return nodes.stream()
                .filter(node -> nodeName.equals(node.getNode()))
                .anyMatch(node -> "online".equals(node.getStatus()));
        
    } catch (Exception e) {
        return false;
    }
}
```

### 2. Select Node for New VM

```java
public String selectBestNode(Proxmox proxmox) 
        throws ProxmoxAPIError, InterruptedException {
    
    List<PveNodesIndex> nodes = proxmox.getNodes()
            .getIndex()
            .execute();
    
    return nodes.stream()
            .filter(node -> "online".equals(node.getStatus()))
            .min(Comparator.comparingDouble(node -> {
                if (node.getCpu() != null) {
                    return node.getCpu();
                }
                return Double.MAX_VALUE;
            }))
            .map(PveNodesIndex::getNode)
            .orElse(null);
}
```

### 3. Monitor Resource Usage

```java
public void monitorAllNodes(Proxmox proxmox) {
    try {
        List<PveNodesIndex> nodes = proxmox.getNodes()
                .getIndex()
                .execute();
        
        for (PveNodesIndex node : nodes) {
            System.out.println("Node: " + node.getNode());
            
            if (node.getCpu() != null) {
                double cpu = node.getCpu() * 100;
                System.out.printf("CPU: %.2f%%%n", cpu);
                
                if (cpu > 80) {
                    System.err.println("ALERT: High CPU usage on " + node.getNode());
                }
            }
            
            if (node.getMem() != null && node.getMaxmem() != null) {
                double mem = (double) node.getMem() / node.getMaxmem() * 100;
                System.out.printf("Memory: %.2f%%%n", mem);
                
                if (mem > 90) {
                    System.err.println("ALERT: High memory usage on " + node.getNode());
                }
            }
            
            System.out.println();
        }
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        e.printStackTrace();
    }
}
```

## Next Steps

- [Cluster Operations](Cluster-Operations) - Cluster-wide operations
- [VM Management](VM-Management) - Managing VMs on nodes
- [Container Management](Container-Management) - Managing containers on nodes
- [Storage Management](Storage-Management) - Node storage operations

