# Storage Management

PVE4J currently supports node-scoped storage inspection.

This is useful for discovering storage state and content before provisioning or cleanup workflows.

## What Is Available

- list storages on a node
- get one storage status
- list storage content
- get storage RRD data

## Start From a Node

```java
var storage = proxmox.getNodes().get("pve-node-01").getStorage();
```

## List Storages on a Node

```java
var storages = storage.getIndex().execute();
```

## Select One Storage

```java
var localLvm = storage.get("local-lvm");
```

## Read Storage Status

```java
var status = localLvm.getStatus().execute();
```

## List Storage Content

```java
var content = localLvm.getContent().execute();
```

Example:

```java
for (var item : localLvm.getContent().execute()) {
    System.out.println(item.getVolid() + " -> " + item.getContent());
}
```

## Read Storage RRD Data

```java
var rrd = localLvm.getRrd().execute();
```

## Current Limits

Storage support is intentionally narrow today.

- It is tied to `/nodes/{node}/storage`.
- It is mostly read-only.
- Top-level `/storage` coverage is not part of the current implementation.

If you need storage orchestration beyond status and content inspection, check [Coverage and Limitations](Coverage-and-Limitations) first.

## Related Pages

- [Node Management](Node-Management)
- [VM Management](VM-Management)
- [Container Management](Container-Management)
