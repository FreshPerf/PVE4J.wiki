# Node Management

Node operations start from `proxmox.getNodes()`.

At the node level, PVE4J focuses on:

- listing nodes
- reading node status and version
- branching into node-scoped QEMU, LXC, and storage facades

## List Nodes

```java
var nodes = proxmox.getNodes().getIndex().execute();
```

Example:

```java
for (var node : proxmox.getNodes().getIndex().execute()) {
    System.out.println(node.getNode() + " -> " + node.getStatus());
}
```

## Select One Node

```java
var node = proxmox.getNodes().get("pve-node-01");
```

Once you have the node facade you can ask for:

- `getStatus()`
- `getVersion()`
- `getQemu()`
- `getLxc()`
- `getStorage()`

## Read Node Status

```java
var status = proxmox.getNodes()
    .get("pve-node-01")
    .getStatus()
    .execute();
```

## Read Node Version

```java
var version = proxmox.getNodes()
    .get("pve-node-01")
    .getVersion()
    .execute();
```

## Branch Into Node-Scoped Domains

### QEMU

```java
var qemu = proxmox.getNodes().get("pve-node-01").getQemu();
```

### LXC

```java
var lxc = proxmox.getNodes().get("pve-node-01").getLxc();
```

### Storage

```java
var storage = proxmox.getNodes().get("pve-node-01").getStorage();
```

## Scope Limits

Node support in PVE4J does not currently include many node administration endpoints such as:

- network
- firewall
- apt
- services
- disks
- certificates
- scan
- hardware

If you need those surfaces, check [Coverage and Limitations](Coverage-and-Limitations) first.

## Related Pages

- [VM Management](VM-Management)
- [Container Management](Container-Management)
- [Storage Management](Storage-Management)
