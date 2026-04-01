# Error Handling

PVE4J surfaces both transport/API failures and local validation failures clearly. In practice, there are three categories you should expect.

## 1. `ProxmoxAPIError`

This is the main checked exception for failed API requests.

It can include:

- the HTTP status code
- the response body
- the target URL

### Example

```java
try {
    proxmox.getVersion().execute();
} catch (ProxmoxAPIError e) {
    System.err.println(e.getMessage());
    System.err.println(e.getStatusCode());
    System.err.println(e.getUrl());
    System.err.println(e.getResponseBody());
}
```

## 2. `InterruptedException`

`execute()` can also throw `InterruptedException`, especially when waiting or sleeping between retries.

```java
try {
    var task = vm.start().waitForCompletion(proxmox).execute();
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

## 3. `IllegalArgumentException`

Some errors are caught before any HTTP call is sent. For example:

- invalid VM IDs
- blank node names
- unsupported option values such as an invalid RRD timeframe
- missing required create options such as LXC `ostemplate`

These are standard Java validation errors raised locally by PVE4J.

## Good Default Pattern

```java
try {
    var version = proxmox.getVersion().execute();
    System.out.println(version.getVersion());
} catch (ProxmoxAPIError e) {
    System.err.println("API failure: " + e.getMessage());
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

## Interpreting Common Failures

### `401 Unauthorized`

Usually means:

- the API token is wrong
- the password login failed
- the wrong realm was used
- the ticket has become invalid

### `403 Forbidden`

The identity is authenticated but not allowed to perform the action.

### `404 Not Found`

Usually means the resource does not exist on that node, or you are using the wrong node/path combination.

### `5xx`

Server-side failure. These are the ones that can participate in automatic retry logic.

## Retry Behavior

PVE4J only retries `ProxmoxAPIError` instances when the HTTP status is:

- `429`
- `503`
- any `5xx`

Everything else fails immediately.

## Task Failures

If you wait for a task and the task completes unsuccessfully, the wait flow can still fail with a `ProxmoxAPIError`.

If you are manually inspecting task status, use:

```java
var status = proxmox.getTaskStatus(task).execute();

if (!status.isSuccessful()) {
    System.err.println(status.getExitstatus());
}
```

## Practical Advice

- Log `statusCode`, `url`, and `responseBody` when debugging production issues.
- Restore the interrupt flag when handling `InterruptedException`.
- Do not add blanket retries for permission or validation failures.
- Let local `IllegalArgumentException` failures fail fast during development.

## Related Pages

- [Authentication](Authentication)
- [Request API](Request-API)
- [Task Handling](Task-Handling)
