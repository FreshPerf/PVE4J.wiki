# Task Handling

Many Proxmox operations are asynchronous on the server side. PVE4J models those operations with `PveTask` and `PveTaskStatus`.

## When You Get a Task

You will usually receive a `PveTask` for operations such as:

- VM creation, start, stop, clone, migrate, backup, delete, snapshot rollback
- container creation, start, stop, clone, migrate, delete, snapshot rollback
- some firewall and snapshot operations

## `PveTask`

`PveTask` mainly wraps the Proxmox UPID and parses useful metadata from it.

Useful getters include:

- `getUpid()`
- `getNode()`
- `getType()`
- `getId()`
- `getUser()`

## Wait for Completion Automatically

This is the most common pattern.

```java
var task = proxmox.getNodes()
    .get("pve-node-01")
    .getQemu()
    .get(101)
    .start()
    .taskCheckDelay(Duration.ofSeconds(2))
    .taskTimeout(Duration.ofMinutes(10))
    .waitForCompletion(proxmox)
    .execute();
```

## Wait for Completion Manually

This is useful if you want to submit the action first and decide later when to block.

```java
import fr.freshperf.pve4j.request.ProxmoxRequest;

var task = proxmox.getNodes()
    .get("pve-node-01")
    .getQemu()
    .get(101)
    .backup()
    .execute();

ProxmoxRequest.waitForCompletion(proxmox, task);
```

## Query Task Status Yourself

### From a `PveTask`

```java
var status = proxmox.getTaskStatus(task).execute();
```

### From Node and UPID

```java
var status = proxmox.getTaskStatus("pve-node-01", upid).execute();
```

## `PveTaskStatus`

Useful helpers:

- `isRunning()`
- `isCompleted()`
- `isSuccessful()`
- `getExitstatus()`

Example:

```java
var status = proxmox.getTaskStatus(task).execute();

if (status.isSuccessful()) {
    System.out.println("Task finished cleanly");
}
```

## Background Completion Callback

If you do not want to block the current thread, register a callback.

```java
vm.cloneVm(201)
    .onCompletion(status -> {
        if (status.isSuccessful()) {
            System.out.println("Clone completed");
        } else {
            System.err.println(status.getExitstatus());
        }
    }, proxmox)
    .execute();
```

## Polling and Timeout Controls

- `taskCheckDelay(...)` controls how often PVE4J checks the task status
- `taskTimeout(...)` stops waiting after a limit and raises a `ProxmoxAPIError`

This is especially useful for clone, migrate, and backup workflows.

## Shared Thread Resources

Task waiting and callbacks use shared thread infrastructure inside PVE4J. Shut it down once when your application exits:

```java
Proxmox.shutdownGlobalResources();
```

## Practical Guidance

- Use `.waitForCompletion(proxmox)` for scripts and request/response workflows.
- Use `.onCompletion(...)` for background orchestration.
- Increase `taskTimeout(...)` for backup or migration jobs.
- Increase `taskCheckDelay(...)` when very frequent polling is unnecessary.

## Related Pages

- [Request API](Request-API)
- [Error Handling](Error-Handling)
- [VM Management](VM-Management)
- [Container Management](Container-Management)
