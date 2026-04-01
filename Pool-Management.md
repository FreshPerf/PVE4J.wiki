# Pool Management

Pool operations live under `proxmox.getPools()`.

PVE4J supports the common pool workflows needed to organize VMs and storage resources.

## What Is Available

- list pools
- create pools
- get pool details
- update a pool comment
- add or remove VMs
- add or remove storage
- delete pools

## List Pools

```java
var pools = proxmox.getPools().list().execute();
```

## Create a Pool

```java
import fr.freshperf.pve4j.entities.pools.PvePoolCreateOptions;

proxmox.getPools()
    .create(
        "production",
        PvePoolCreateOptions.builder()
            .comment("Production workloads")
            .build()
    )
    .execute();
```

## Select One Pool

```java
var pool = proxmox.getPools().get("production");
```

## Read Pool Details

```java
var details = pool.getDetails().execute();
var vmOnlyDetails = pool.getDetails("qemu").execute();
```

## Update the Pool

```java
import fr.freshperf.pve4j.entities.pools.PvePoolUpdateOptions;

pool.update(
    PvePoolUpdateOptions.builder()
        .comment("Production workloads managed by automation")
        .build()
).execute();
```

## Add or Remove VMs

```java
pool.addVms(List.of(101, 102, 103)).execute();
pool.removeVms(List.of(103)).execute();
```

## Add or Remove Storage

```java
pool.addStorage(List.of("fast-ssd", "backup-nfs")).execute();
pool.removeStorage(List.of("backup-nfs")).execute();
```

## Delete a Pool

```java
pool.delete().execute();
```

## Related Pages

- [Cluster Operations](Cluster-Operations)
- [VM Management](VM-Management)
- [Storage Management](Storage-Management)
