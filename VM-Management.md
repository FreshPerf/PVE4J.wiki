# VM Management

QEMU VM automation is the strongest part of PVE4J.

Everything here starts from:

```java
var qemu = proxmox.getNodes().get("pve-node-01").getQemu();
```

## What Is Available

- list VMs
- create VMs
- inspect status, config, and pending changes
- lifecycle operations
- clone, migrate, and convert to template
- update configuration
- resize, move, and unlink disks
- launch backups
- work with cloud-init
- work with VNC helpers
- work with the guest agent
- read RRD data
- manage snapshots
- manage QEMU VM firewall options, rules, and IP sets

## List VMs on a Node

```java
var vms = qemu.getIndex().execute();
```

Example:

```java
for (var vm : qemu.getIndex().execute()) {
    System.out.println(vm.getVmid() + " " + vm.getName() + " " + vm.getStatus());
}
```

## Select One VM

```java
var vm = qemu.get(101);
```

## Create a VM

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuCreateOptions;

var createTask = qemu.create(
    101,
    PveQemuCreateOptions.builder()
        .name("app-101")
        .description("Application server")
        .memory(4096)
        .cores(4)
        .sockets(1)
        .scsihw("virtio-scsi-pci")
        .scsi(0, "local-lvm:32")
        .ide(2, "local:iso/debian-12.iso,media=cdrom")
        .net(0, "virtio,bridge=vmbr0")
        .agent(true)
        .onboot(true)
        .build()
)
    .waitForCompletion(proxmox)
    .execute();
```

## Read Current State

```java
var status = vm.getStatus().execute();
var config = vm.getConfig().execute();
var pending = vm.getPending().execute();
```

## Lifecycle Operations

Available methods:

- `start()`
- `stop()`
- `shutdown()`
- `reboot()`
- `reset()`
- `suspend()`
- `resume()`
- `delete()`

Example:

```java
vm.start()
    .waitForCompletion(proxmox)
    .execute();
```

## Update Configuration

PVE4J exposes both `updateConfig(...)` and `updateConfigSync(...)`.

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuConfigUpdateOptions;

vm.updateConfig(
    PveQemuConfigUpdateOptions.builder()
        .memory(8192)
        .cores(6)
        .onboot(true)
        .net(0, "virtio,bridge=vmbr0,tag=20")
        .ipconfig(0, "ip=10.10.20.50/24,gw=10.10.20.1")
)
    .waitForCompletion(proxmox)
    .execute();
```

Useful configuration helpers include:

- `memory(...)`
- `cores(...)`
- `sockets(...)`
- `description(...)`
- `onboot(...)`
- `agent(...)`
- `tags(...)`
- `scsi(index, value)`
- `virtio(index, value)`
- `ide(index, value)`
- `net(index, value)`
- `ipconfig(index, value)`

## Clone a VM or Template

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuCloneOptions;

vm.cloneVm(
    201,
    PveQemuCloneOptions.builder()
        .name("app-201")
        .description("Cloned from template 101")
        .target("pve-node-02")
        .storage("fast-ssd")
        .full(true)
)
    .waitForCompletion(proxmox)
    .execute();
```

## Migrate a VM

```java
vm.migrate("pve-node-02", true, "fast-ssd")
    .waitForCompletion(proxmox)
    .execute();
```

Arguments are:

- target node
- whether to request live migration
- optional target storage

## Convert a VM to a Template

```java
vm.template()
    .waitForCompletion(proxmox)
    .execute();
```

## Backup a VM

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.PveQemuBackupOptions;

vm.backup(
    PveQemuBackupOptions.builder()
        .storage("backup-nfs")
        .mode("snapshot")
        .compress("zstd")
        .protected_(true)
)
    .taskTimeout(Duration.ofHours(1))
    .waitForCompletion(proxmox)
    .execute();
```

## Disk Operations

### Resize a Disk

```java
vm.resize("scsi0", "+20G")
    .waitForCompletion(proxmox)
    .execute();
```

### Move a Disk

```java
vm.moveDisk("scsi0", "bulk-storage")
    .waitForCompletion(proxmox)
    .execute();
```

### Unlink a Disk

```java
vm.unlink("unused0").execute();
```

## Cloud-Init

Cloud-init helpers live under `vm.getCloudInit()`.

```java
var cloudInit = vm.getCloudInit();

var config = cloudInit.getConfig().execute();
var userData = cloudInit.dump("user").execute();
cloudInit.update().execute();
```

Valid dump types are `user`, `network`, and `meta`.

## Guest Agent

Guest agent helpers live under `vm.getAgent()`.

Available capabilities include:

- guest info
- host name
- OS info
- time and timezone
- users
- vCPU information
- network interfaces
- filesystem info
- freeze status, freeze, thaw
- fstrim
- ping
- guest-agent shutdown

Example:

```java
var agent = vm.getAgent();

var info = agent.getInfo().execute();
var hostname = agent.getHostName().execute();
var interfaces = agent.getNetworkInterfaces().execute();
```

## VNC and Console Helpers

VNC helpers live under `vm.getVnc()`.

```java
var vnc = vm.getVnc();
var proxy = vnc.getVncProxy().execute();

String websocketUrl = vnc.getVncWebsocketUrl(proxy);
String consoleUrl = vnc.getConsoleUrl(proxy);
```

PVE4J also exposes `openVncWebsocket(...)` if you need the API call that opens the websocket session.

## RRD Data

```java
var points = vm.getRrdData("hour").execute();

var maxPoints = vm.getRrdData(
    "day",
    PveQemuRrdDataOptions.builder().cf("MAX")
).execute();
```

Valid timeframes are `hour`, `day`, `week`, `month`, and `year`.

## Related Pages

- [Snapshot Management](Snapshot-Management)
- [Firewall Management](Firewall-Management)
- [Task Handling](Task-Handling)
