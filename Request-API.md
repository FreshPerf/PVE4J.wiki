# Request API

This guide explains the fluent request API in PVE4J.

## Table of Contents

- [ProxmoxRequest](#proxmoxrequest)
- [Request Execution](#request-execution)
- [Retry Configuration](#retry-configuration)
- [Task Transformers](#task-transformers)
- [Request Patterns](#request-patterns)
- [Advanced Request Handling](#advanced-request-handling)

## ProxmoxRequest

All PVE4J API calls return a `ProxmoxRequest<T>` object, which provides a fluent interface for configuring and executing requests.

### Basic Structure

```java
ProxmoxRequest<PveVersion> request = proxmox.getVersion();
PveVersion version = request.execute();
```

### Fluent Chaining

```java
PveTask task = proxmox.getNodes()
        .get("pve-node-01")
        .getQemu()
        .get(100)
        .start()
        .waitForCompletion(proxmox)
        .execute();
```

## Request Execution

### Simple Execution

Execute the request immediately:

```java
try {
    PveVersion version = proxmox.getVersion().execute();
    System.out.println("Version: " + version.getVersion());
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Deferred Execution

Store the request and execute later:

```java
ProxmoxRequest<PveVersion> versionRequest = proxmox.getVersion();

// Later...
PveVersion version = versionRequest.execute();
```

### Asynchronous Execution

`executeAsync()` runs the request on a virtual thread, with the same retry, task waiting and callback behavior as `execute()`, and returns a `CompletableFuture`:

```java
CompletableFuture<PveVersion> future = proxmox.getVersion().executeAsync();
PveVersion version = future.join();
```

If the request fails, the future completes exceptionally with a `CompletionException` whose cause is the `ProxmoxAPIError` (or `InterruptedException`) that `execute()` would have thrown. Cancelling the future does not abort a request already sent to Proxmox.

## Retry Configuration

PVE4J supports automatic retries for transient failures.

### Basic Retry

```java
PveVersion version = proxmox.getVersion()
        .retry(3)  // Retry up to 3 times on failure
        .execute();
```

### Retry with Custom Delay

```java
import java.time.Duration;

PveVersion version = proxmox.getVersion()
        .retry(3)
        .retryDelay(2000)  // Wait 2 seconds between retries
        .execute();

// Or using Duration
PveVersion version = proxmox.getVersion()
        .retry(3)
        .retryDelay(Duration.ofSeconds(5))
        .execute();
```

Retries are automatically triggered for transient errors — HTTP 429 (Too Many Requests) and any 5xx (Server Errors) — but only on side-effect-free requests: `GET`, `HEAD` and `OPTIONS`. Requests that change state (`POST`, `PUT`, `PATCH`, `DELETE`) are **not** retried automatically, since a request that failed after Proxmox had already accepted it could otherwise be applied twice (a duplicated clone, a disk grown twice by a relative `+1G` resize, or an already-completed delete reported as a spurious failure).

The retry policy applies to the **initial API call only**. Once Proxmox has returned a task, waiting for that task is never retried — if status polling fails, the request is not re-executed because the task may still be running server-side.

### Retrying State-Changing Requests

When you know an operation is safe to re-run, opt in explicitly with `retryOnAllMethods()`:

```java
// A config update that sets absolute values is safe to re-run
PveQemuConfigUpdateOptions config = PveQemuConfigUpdateOptions.builder()
        .memory(4096)
        .cores(2)
        .build();

proxmox.getNodes()
        .get("pve-node-01")
        .getQemu()
        .get(100)
        .updateConfig(config)
        .retry(3)
        .retryOnAllMethods()  // also retry POST/PUT/PATCH/DELETE — use only when re-running is harmless
        .execute();
```

## Task Transformers

For operations that return tasks, PVE4J provides transformation options.

### Wait for Completion

Block until the task completes:

```java
PveTask task = proxmox.getNodes()
        .get("pve-node-01")
        .getQemu()
        .get(100)
        .start()
        .waitForCompletion(proxmox)
        .execute();

// Task is guaranteed to be completed here
```

### Custom Task Polling Interval

By default, task status is checked every second, with a few earlier checks to notice short tasks quickly (see [Task Handling](Task-Handling#wait-with-custom-polling-interval)). You can customize this:

```java
import java.time.Duration;

PveTask task = proxmox.getNodes()
        .get("pve-node-01")
        .getQemu()
        .get(100)
        .start()
        .waitForCompletion(proxmox)
        .taskCheckDelay(5000)  // Check every 5 seconds
        .execute();

// Or using Duration
PveTask task = proxmox.getNodes()
        .get("pve-node-01")
        .getQemu()
        .get(100)
        .cloneVm(200)
        .waitForCompletion(proxmox)
        .taskCheckDelay(Duration.ofSeconds(10))  // Check every 10 seconds for long operations
        .execute();
```

### Task Timeout

By default, waiting for a task is capped at **30 minutes** (`ProxmoxRequest.DEFAULT_TASK_TIMEOUT`); if the task has not reached a terminal state by then, a `ProxmoxAPIError` is thrown. Override it with `taskTimeout()`, or pass `null` to wait indefinitely:

```java
PveTask task = proxmox.getNodes()
        .get("pve-node-01")
        .getQemu()
        .get(100)
        .cloneVm(200)
        .waitForCompletion(proxmox)
        .taskTimeout(Duration.ofMinutes(5))  // or null to disable the timeout
        .taskCheckDelay(Duration.ofSeconds(2))
        .execute();
```

### Asynchronous Callback

Execute a callback when the task completes. `onCompletion()` takes a `TaskCompletionCallback`, whose `onComplete(PveTaskStatus)` is invoked for **every** terminal state — check `isSuccessful()` to tell success from failure:

```java
proxmox.getNodes()
        .get("pve-node-01")
        .getQemu()
        .get(100)
        .start()
        .onCompletion(status -> {
            if (status.isSuccessful()) {
                System.out.println("Task completed successfully!");
            } else {
                System.err.println("Task failed: " + status.getExitstatus());
            }
        }, proxmox)
        .execute();

// Continues immediately while task runs in background
```

`TaskCompletionCallback` also exposes a default `onError(Throwable)` method, called when the task status could not be determined (network error while polling, timeout, or interruption) — the task itself may still be running on Proxmox. Implement the interface to handle both cases:

```java
.onCompletion(new TaskCompletionCallback() {
    @Override
    public void onComplete(PveTaskStatus status) {
        System.out.println("Finished: " + status.getExitstatus());
    }

    @Override
    public void onError(Throwable cause) {
        System.err.println("Could not track task: " + cause.getMessage());
    }
}, proxmox)
```

### Static Wait for Completion

You can also wait for a task after execution using the static method:

```java
import fr.freshperf.pve4j.request.ProxmoxRequest;

PveTask task = vm.start().execute();

// Wait with default 1 second polling and the default 30 minute timeout
ProxmoxRequest.waitForCompletion(proxmox, task);

// Or with custom polling interval (still the default 30 minute timeout)
ProxmoxRequest.waitForCompletion(proxmox, task, 5000);  // 5 second polling

// Or with an explicit polling interval and timeout
ProxmoxRequest.waitForCompletion(proxmox, task, Duration.ofSeconds(2), Duration.ofMinutes(5));
```

## Request Patterns

### Pattern 1: Immediate Execution

```java
// Execute immediately
PveVersion version = proxmox.getVersion().execute();
```

**Use case**: Quick operations where you need the result immediately.

### Pattern 2: Conditional Execution

```java
ProxmoxRequest<PveQemuStatus> statusRequest = vm.getStatus();

if (someCondition) {
    PveQemuStatus status = statusRequest.execute();
    // Use status
}
```

**Use case**: Execute based on runtime conditions.

### Pattern 3: Batch Preparation

```java
List<ProxmoxRequest<PveQemuStatus>> requests = new ArrayList<>();

for (int vmid : vmids) {
    requests.add(proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(vmid)
            .getStatus());
}

// Execute all requests
for (ProxmoxRequest<PveQemuStatus> request : requests) {
    PveQemuStatus status = request.execute();
    // Process status
}
```

**Use case**: Prepare multiple requests and execute in batch.

### Pattern 4: Error Handling Chain

```java
try {
    PveVersion version = proxmox.getVersion().execute();
    List<PveNodesIndex> nodes = proxmox.getNodes().getIndex().execute();
    // Continue with more operations
} catch (ProxmoxAPIError e) {
    // Handle all errors in one place
    System.err.println("API Error: " + e.getMessage());
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

**Use case**: Chain multiple operations with unified error handling.

## Advanced Request Handling

### Parallel Execution

Each request spends most of its time waiting for Proxmox, so independent requests complete much faster when issued together with `executeAsync()`:

```java
PveQemu qemu = proxmox.getNodes().get("pve-node-01").getQemu();

List<CompletableFuture<PveQemuStatus>> futures = List.of(100, 101, 102, 103, 104).stream()
        .map(vmid -> qemu.get(vmid).getStatus().executeAsync())
        .toList();

List<PveQemuStatus> statuses = futures.stream()
        .map(CompletableFuture::join)
        .toList();
```

Proxmox only serves a limited number of requests in parallel (about 8 on a default installation), so bound the number of calls in flight for large batches. To read the status of every guest, a single `proxmox.getCluster().getResources("vm")` call is cheaper still.

### Request Composition

Compose multiple requests into a workflow:

```java
public PveQemuStatus ensureVMRunning(Proxmox proxmox, String node, int vmid) 
        throws ProxmoxAPIError, InterruptedException {
    
    // Get current status
    PveQemuStatus status = proxmox.getNodes()
            .get(node)
            .getQemu()
            .get(vmid)
            .getStatus()
            .execute();
    
    // Start if not running
    if (!"running".equals(status.getStatus())) {
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .start()
                .waitForCompletion(proxmox)
                .execute();
        
        // Get updated status
        status = proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .getStatus()
                .execute();
    }
    
    return status;
}
```

### Conditional Request Chains

```java
public class VMWorkflow {
    
    public void deployVM(Proxmox proxmox, int templateId, int newVmid) 
            throws ProxmoxAPIError, InterruptedException {
        
        // Clone from template
        proxmox.getNodes()
                .get("pve-node-01")
                .getQemu()
                .get(templateId)
                .cloneVm(newVmid)
                .waitForCompletion(proxmox)
                .execute();
        
        // Update configuration
        PveQemuConfigUpdateOptions config = PveQemuConfigUpdateOptions.builder()
                .memory(4096)
                .cores(2)
                .build();
        
        proxmox.getNodes()
                .get("pve-node-01")
                .getQemu()
                .get(newVmid)
                .updateConfig(config)
                .waitForCompletion(proxmox)
                .execute();
        
        // Start the VM
        proxmox.getNodes()
                .get("pve-node-01")
                .getQemu()
                .get(newVmid)
                .start()
                .waitForCompletion(proxmox)
                .execute();
        
        System.out.println("VM " + newVmid + " deployed successfully");
    }
}
```

### Reuse Request Objects

```java
// Define request once
ProxmoxRequest<PveQemuStatus> statusRequest = vm.getStatus();

// Execute multiple times if needed
PveQemuStatus status1 = statusRequest.execute();
Thread.sleep(5000);
PveQemuStatus status2 = statusRequest.execute();
```

## Request Lifecycle

```
1. Request Creation
   ↓
2. Configuration (optional)
   - retry() / retryDelay()
   - waitForCompletion() / taskTimeout() / taskCheckDelay()
   - onCompletion()
   ↓
3. Execution
   - execute() / executeAsync()
   ↓
4. HTTP Request
   ↓
5. Response Processing
   ↓
6. Result/Exception
```

## Next Steps

- [Task Handling](Task-Handling) - Detailed task management
- [Error Handling](Error-Handling) - Exception handling strategies
- [VM Management](VM-Management) - Practical request examples
