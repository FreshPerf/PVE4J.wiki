# Firewall Management

PVE4J currently supports firewall management for QEMU VMs.

This support includes:

- firewall options
- firewall rules
- firewall IP sets and IP set members

It does not currently cover node-level or cluster-level firewall surfaces.

## Start From a VM

```java
var firewall = proxmox.getNodes()
    .get("pve-node-01")
    .getQemu()
    .get(101)
    .getFirewall();
```

## Firewall Options

### Read Current Options

```java
var options = firewall.getOptions().execute();
```

### Update Options

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.firewall.PveQemuFirewallOptionsUpdate;

firewall.updateOptions(
    PveQemuFirewallOptionsUpdate.builder()
        .enable(true)
        .policyIn("DROP")
        .policyOut("ACCEPT")
        .dhcp(true)
        .ndp(true)
)
    .waitForCompletion(proxmox)
    .execute();
```

## Firewall Rules

Rules live under `firewall.getRules()`.

### List Rules

```java
var rules = firewall.getRules().list().execute();
```

### Create a Rule

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.firewall.rules.PveFirewallRuleCreateOptions;

firewall.getRules().create(
    PveFirewallRuleCreateOptions.builder()
        .type("in")
        .action("ACCEPT")
        .proto("tcp")
        .dport("22")
        .source("192.168.10.0/24")
        .comment("Allow SSH from admin LAN")
        .enable(true)
        .build()
).execute();
```

### Update or Delete a Rule

```java
firewall.getRules().update(
    0,
    PveFirewallRuleCreateOptions.builder()
        .type("in")
        .action("ACCEPT")
        .macro("SSH")
        .source("192.168.10.0/24")
).execute();

firewall.getRules().delete(0).execute();
```

## IP Sets

IP set operations live under `firewall.getIpSet()`.

### List IP Sets

```java
var ipSets = firewall.getIpSet().list().execute();
```

### Create or Rename an IP Set

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.firewall.ipset.PveQemuFirewallIpSetCreateOptions;

firewall.getIpSet().create(
    "admin-nets",
    PveQemuFirewallIpSetCreateOptions.builder()
        .comment("Administrative source networks")
)
    .waitForCompletion(proxmox)
    .execute();

firewall.getIpSet().rename(
    "admin-nets",
    "trusted-admin-nets",
    PveQemuFirewallIpSetCreateOptions.builder().comment("Renamed set")
)
    .waitForCompletion(proxmox)
    .execute();
```

### Add, Read, Update, and Delete Members

```java
import fr.freshperf.pve4j.entities.nodes.node.qemu.firewall.ipset.PveQemuFirewallIpSetMemberCreateOptions;
import fr.freshperf.pve4j.entities.nodes.node.qemu.firewall.ipset.PveQemuFirewallIpSetMemberUpdateOptions;

firewall.getIpSet().addMember(
    "trusted-admin-nets",
    "192.168.10.0/24",
    PveQemuFirewallIpSetMemberCreateOptions.builder()
        .comment("Office LAN")
        .nomatch(false)
)
    .waitForCompletion(proxmox)
    .execute();

var member = firewall.getIpSet()
    .getMember("trusted-admin-nets", "192.168.10.0/24")
    .execute();

firewall.getIpSet().updateMember(
    "trusted-admin-nets",
    "192.168.10.0/24",
    PveQemuFirewallIpSetMemberUpdateOptions.builder()
        .comment("Primary office LAN")
)
    .waitForCompletion(proxmox)
    .execute();

firewall.getIpSet().deleteMember("trusted-admin-nets", "192.168.10.0/24", null)
    .waitForCompletion(proxmox)
    .execute();
```

## Scope Limits

This page is only about QEMU VM firewall support.

PVE4J does not currently expose:

- node firewall management
- cluster firewall management
- LXC firewall management

## Related Pages

- [VM Management](VM-Management)
- [Coverage and Limitations](Coverage-and-Limitations)
