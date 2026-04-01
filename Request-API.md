# Request API

Almost every user-facing operation in PVE4J returns a `ProxmoxRequest<T>`.

This is the core abstraction of the library.

## The Model

- the request is created first
- you optionally configure retries or task handling
- nothing is sent yet
- the HTTP call happens only when you call `.execute()`

## Simple Example

```java
var request = proxmox.getVersion();

// No HTTP call yet.

var version = request.execute();
```

## Typical Fluent Chain

```java
var task = proxmox.getNodes()
    .get("pve-node-01")
    .getQemu()
    .get(101)
    .cloneVm(201)
    .retry(3)
    .retryDelay(Duration.ofSeconds(2))
    .taskCheckDelay(Duration.ofSeconds(5))
    .taskTimeout(Duration.ofMinutes(30))
    .waitForCompletion(proxmox)
    .execute();
```

## Methods You Can Chain

- `retry(int attempts)`
- `retryDelay(long milliseconds)`
- `retryDelay(Duration duration)`
- `taskCheckDelay(long milliseconds)`
- `taskCheckDelay(Duration duration)`
- `taskTimeout(Duration timeout)`
- `waitForCompletion(Proxmox proxmox)`
- `onCompletion(TaskCompletionCallback callback, Proxmox proxmox)`
- `execute()`

## Retry Behavior

Retries are only applied for transient-looking API failures:

- `429`
- `503`
- `5xx`

They are not applied to every failure. Validation errors, missing resources, or permission errors still fail immediately.

Example:

```java
var resources = proxmox.getCluster()
    .getResources()
    .retry(2)
    .retryDelay(Duration.ofSeconds(1))
    .execute();
```

## Task-Aware Requests

If an operation returns a `PveTask`, `ProxmoxRequest` can handle that task for you.

### Wait Inline

```java
var task = vm.start()
    .waitForCompletion(proxmox)
    .execute();
```

### Register a Callback

```java
vm.backup()
    .taskTimeout(Duration.ofHours(1))
    .onCompletion(status -> {
        if (status.isSuccessful()) {
            System.out.println("Backup complete");
        }
    }, proxmox)
    .execute();
```

## Storing Requests

Because execution is lazy, you can prepare requests and decide later whether to run them.

```java
var statusRequest = proxmox.getNodes()
    .get("pve-node-01")
    .getQemu()
    .get(101)
    .getStatus();

if (shouldCheckVm) {
    var status = statusRequest.execute();
}
```

## Static Wait Helper

You can also wait on a task after the original request has already executed.

```java
import fr.freshperf.pve4j.request.ProxmoxRequest;

var task = vm.migrate("pve-node-02", true, null).execute();

ProxmoxRequest.waitForCompletion(proxmox, task);
```

With custom polling and timeout:

```java
ProxmoxRequest.waitForCompletion(
    proxmox,
    task,
    Duration.ofSeconds(5),
    Duration.ofMinutes(20)
);
```

## Best Practices

- Build the request close to the code that owns the decision to execute it.
- Add retries only where transient failures are plausible.
- For task-returning calls, decide explicitly whether you want synchronous waiting or background completion.
- Treat `.execute()` as the point where exceptions can be raised.

## Related Pages

- [Task Handling](Task-Handling)
- [Error Handling](Error-Handling)
- [VM Management](VM-Management)
- [Container Management](Container-Management)
