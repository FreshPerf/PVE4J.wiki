# Cluster Operations

Cluster operations live under `proxmox.getCluster()`.

This part of PVE4J covers cluster visibility and HA resources, not the full datacenter administration surface.

## What Is Available

- `getIndex()`
- `getStatus()`
- `getNextId()`
- `getResources()`
- `getResources(String type)`
- `getHa()`

## Get the Next Free VMID

```java
int nextId = proxmox.getCluster().getNextId().execute();
```

This is the easiest way to allocate a VM or container ID before provisioning.

## Inspect Cluster Status

```java
var status = proxmox.getCluster().getStatus().execute();
```

Use this when you want a cluster-wide view of online members and quorum state.

## List Cluster Resources

```java
var resources = proxmox.getCluster().getResources().execute();
```

Or filter by type:

```java
var vms = proxmox.getCluster().getResources("vm").execute();
var storages = proxmox.getCluster().getResources("storage").execute();
var nodes = proxmox.getCluster().getResources("node").execute();
```

Supported filter values are the Proxmox resource types exposed by the endpoint.

## HA Resource Management

HA operations are exposed by `proxmox.getCluster().getHa()`.

### List HA Resources

```java
var haResources = proxmox.getCluster().getHa().listResources().execute();
```

### Read One HA Resource

```java
var resource = proxmox.getCluster().getHa().getResource("vm:101").execute();
```

### Create an HA Resource

```java
import fr.freshperf.pve4j.entities.cluster.ha.PveHaResourceCreateOptions;

proxmox.getCluster().getHa()
    .createResource(
        "vm:101",
        PveHaResourceCreateOptions.builder()
            .group("production")
            .state("started")
            .maxRestart(3)
            .maxRelocate(3)
            .comment("Critical service")
            .build()
    )
    .execute();
```

### Change Requested State

```java
proxmox.getCluster().getHa()
    .setResourceState("vm:101", "disabled")
    .execute();
```

### Delete an HA Resource

```java
proxmox.getCluster().getHa().deleteResource("vm:101").execute();
```

## What This Page Does Not Cover

PVE4J does not currently cover many cluster-level areas such as:

- cluster firewall
- cluster SDN
- cluster backup jobs
- cluster notifications
- cluster replication
- cluster ceph

See [Coverage and Limitations](Coverage-and-Limitations) for the current boundaries.

## Related Pages

- [Node Management](Node-Management)
- [VM Management](VM-Management)
- [Pool Management](Pool-Management)
