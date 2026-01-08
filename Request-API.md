# Request API

This guide explains the fluent request API in Proxmox4J.

## Table of Contents

- [ProxmoxRequest](#proxmoxrequest)
- [Request Execution](#request-execution)
- [Task Transformers](#task-transformers)
- [Best Practices](#best-practices)

## ProxmoxRequest

All Proxmox4J API calls return a `ProxmoxRequest<T>` object, which provides a fluent interface for configuring and executing requests.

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

## Retry Configuration

Proxmox4J supports automatic retries for transient failures.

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

Retries are automatically triggered for:
- HTTP 429 (Too Many Requests)
- HTTP 503 (Service Unavailable)
- HTTP 5xx (Server Errors)

## Task Transformers

For operations that return tasks, Proxmox4J provides transformation options.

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

By default, task status is checked every second. You can customize this:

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

### Asynchronous Callback

Execute a callback when the task completes:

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

### Static Wait for Completion

You can also wait for a task after execution using the static method:

```java
import fr.freshperf.proxmox4j.request.ProxmoxRequest;

PveTask task = vm.start().execute();

// Wait for the task with default 1 second polling
ProxmoxRequest.waitForCompletion(proxmox, task);

// Or with custom polling interval
ProxmoxRequest.waitForCompletion(proxmox, task, 5000);  // 5 second polling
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

Execute multiple requests in parallel using streams:

```java
import java.util.concurrent.*;
import java.util.stream.*;

ExecutorService executor = Executors.newFixedThreadPool(5);

List<Integer> vmids = Arrays.asList(100, 101, 102, 103, 104);

List<CompletableFuture<PveQemuStatus>> futures = vmids.stream()
    .map(vmid -> CompletableFuture.supplyAsync(() -> {
        try {
            return proxmox.getNodes()
                    .get("pve-node-01")
                    .getQemu()
                    .get(vmid)
                    .getStatus()
                    .execute();
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }, executor))
    .collect(Collectors.toList());

// Wait for all to complete
CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

// Get results
List<PveQemuStatus> statuses = futures.stream()
    .map(CompletableFuture::join)
    .collect(Collectors.toList());

executor.shutdown();
```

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

## Best Practices

### 1. Handle Exceptions Properly

```java
try {
    result = request.execute();
} catch (ProxmoxAPIError e) {
    // Handle API errors
    System.err.println("API Error: " + e.getMessage());
} catch (InterruptedException e) {
    // Restore interrupt status
    Thread.currentThread().interrupt();
}
```

### 2. Use Appropriate Execution Mode

```java
// For quick operations - execute immediately
PveVersion version = proxmox.getVersion().execute();

// For long operations - wait for completion
PveTask task = vm.clone(200).waitForCompletion(proxmox).execute();

// For background operations - use callbacks
vm.start().onCompletion(status -> {
    // Handle completion
}, proxmox).execute();
```

### 3. Chain Operations Logically

```java
// Good - logical flow
PveQemuStatus status = vm.getStatus().execute();
if ("stopped".equals(status.getStatus())) {
    vm.start().waitForCompletion(proxmox).execute();
}

// Less ideal - unnecessary waiting
vm.start().execute(); // Don't know if it completed
Thread.sleep(5000); // Arbitrary wait
```

### 4. Reuse Request Objects When Appropriate

```java
// Define request once
ProxmoxRequest<PveQemuStatus> statusRequest = vm.getStatus();

// Execute multiple times if needed
PveQemuStatus status1 = statusRequest.execute();
Thread.sleep(5000);
PveQemuStatus status2 = statusRequest.execute();
```

### 5. Clean Up Resources

```java
ExecutorService executor = Executors.newFixedThreadPool(10);
try {
    // Your parallel operations
} finally {
    executor.shutdown();
    try {
        if (!executor.awaitTermination(60, TimeUnit.SECONDS)) {
            executor.shutdownNow();
        }
    } catch (InterruptedException e) {
        executor.shutdownNow();
        Thread.currentThread().interrupt();
    }
}
```

## Request Lifecycle

```
1. Request Creation
   ↓
2. Configuration (optional)
   - waitForCompletion()
   - onCompletion()
   ↓
3. Execution
   - execute()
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
