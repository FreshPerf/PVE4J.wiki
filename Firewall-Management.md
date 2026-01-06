# Firewall Management

This guide covers VM firewall configuration and IP Set management in Proxmox4J.

## Table of Contents

- [Firewall Options](#firewall-options)
- [IP Set Management](#ip-set-management)
- [IP Set Entries](#ip-set-entries)
- [Best Practices](#best-practices)

## Firewall Options

### Get Firewall Options

```java
import fr.freshperf.proxmox4j.entities.nodes.node.qemu.firewall.PveQemuFirewallOptions;

try {
    PveQemuFirewallOptions options = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .getOptions()
            .execute();
    
    System.out.println("DHCP: " + options.getDhcp());
    System.out.println("Enabled: " + options.getEnable());
    System.out.println("IPv6: " + options.getIpv6());
    System.out.println("Log Level In: " + options.getLogLevelIn());
    System.out.println("Log Level Out: " + options.getLogLevelOut());
    System.out.println("MAC Filter: " + options.getMacfilter());
    System.out.println("NDP: " + options.getNdp());
    System.out.println("Policy In: " + options.getPolicyIn());
    System.out.println("Policy Out: " + options.getPolicyOut());
    System.out.println("RADV: " + options.getRadv());
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Update Firewall Options

```java
import fr.freshperf.proxmox4j.entities.nodes.node.qemu.firewall.PveQemuFirewallOptionsUpdate;
import fr.freshperf.proxmox4j.entities.PveTask;

try {
    PveQemuFirewallOptionsUpdate options = PveQemuFirewallOptionsUpdate.builder()
            .enable(true)
            .dhcp(true)
            .ipv6(true)
            .logLevelIn("info")
            .logLevelOut("info")
            .policyIn("DROP")
            .policyOut("ACCEPT")
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .updateOptions(options)
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Firewall options updated successfully!");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Enable Firewall

```java
try {
    PveQemuFirewallOptionsUpdate options = PveQemuFirewallOptionsUpdate.builder()
            .enable(true)
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .updateOptions(options)
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Firewall enabled for VM 100");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Disable Firewall

```java
try {
    PveQemuFirewallOptionsUpdate options = PveQemuFirewallOptionsUpdate.builder()
            .enable(false)
            .build();
    
    PveTask task = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .updateOptions(options)
            .waitForCompletion(proxmox)
            .execute();
    
    System.out.println("Firewall disabled for VM 100");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## IP Set Management

### List IP Sets

```java
import fr.freshperf.proxmox4j.entities.nodes.node.qemu.firewall.ipset.PveQemuFirewallIpSet;
import java.util.List;

try {
    List<PveQemuFirewallIpSet> ipsets = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .ipset()
            .getIndex()
            .execute();
    
    for (PveQemuFirewallIpSet ipset : ipsets) {
        System.out.println("Name: " + ipset.getName());
        System.out.println("Comment: " + ipset.getComment());
        System.out.println("---");
    }
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Create IP Set

```java
import fr.freshperf.proxmox4j.entities.nodes.node.qemu.firewall.ipset.PveQemuFirewallIpSetCreateOptions;

try {
    PveQemuFirewallIpSetCreateOptions options = PveQemuFirewallIpSetCreateOptions.builder()
            .name("trusted-ips")
            .comment("Trusted IP addresses for administrative access")
            .build();
    
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .ipset()
            .create(options)
            .execute();
    
    System.out.println("IP Set 'trusted-ips' created successfully!");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Delete IP Set

```java
try {
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .ipset()
            .get("trusted-ips")
            .delete()
            .execute();
    
    System.out.println("IP Set deleted");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## IP Set Entries

### List IP Set Members

```java
import fr.freshperf.proxmox4j.entities.nodes.node.qemu.firewall.ipset.PveQemuFirewallIpSetMember;
import java.util.List;

try {
    List<PveQemuFirewallIpSetMember> members = proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .ipset()
            .get("trusted-ips")
            .getMembers()
            .execute();
    
    System.out.println("IP Set Members:");
    for (PveQemuFirewallIpSetMember member : members) {
        System.out.println("CIDR: " + member.getCidr());
        System.out.println("Comment: " + member.getComment());
        System.out.println("No Match: " + member.getNomatch());
        System.out.println("---");
    }
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Add IP to IP Set

```java
import fr.freshperf.proxmox4j.entities.nodes.node.qemu.firewall.ipset.PveQemuFirewallIpSetMemberCreateOptions;

try {
    PveQemuFirewallIpSetMemberCreateOptions options = 
            PveQemuFirewallIpSetMemberCreateOptions.builder()
                    .cidr("192.168.1.100/32")
                    .comment("Admin workstation")
                    .build();
    
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .ipset()
            .get("trusted-ips")
            .addMember(options)
            .execute();
    
    System.out.println("IP added to IP Set");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Add IP Range to IP Set

```java
try {
    PveQemuFirewallIpSetMemberCreateOptions options = 
            PveQemuFirewallIpSetMemberCreateOptions.builder()
                    .cidr("192.168.1.0/24")
                    .comment("Internal network")
                    .build();
    
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .ipset()
            .get("trusted-ips")
            .addMember(options)
            .execute();
    
    System.out.println("IP range added to IP Set");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Update IP Set Member

```java
import fr.freshperf.proxmox4j.entities.nodes.node.qemu.firewall.ipset.PveQemuFirewallIpSetMemberUpdateOptions;

try {
    PveQemuFirewallIpSetMemberUpdateOptions options = 
            PveQemuFirewallIpSetMemberUpdateOptions.builder()
                    .comment("Updated comment for this IP")
                    .build();
    
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .ipset()
            .get("trusted-ips")
            .updateMember("192.168.1.100", options)
            .execute();
    
    System.out.println("IP Set member updated");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

### Remove IP from IP Set

```java
try {
    proxmox.getNodes()
            .get("pve-node-01")
            .getQemu()
            .get(100)
            .firewall()
            .ipset()
            .get("trusted-ips")
            .deleteMember("192.168.1.100")
            .execute();
    
    System.out.println("IP removed from IP Set");
    
} catch (ProxmoxAPIError | InterruptedException e) {
    e.printStackTrace();
}
```

## Common Firewall Configurations

### Basic Web Server

```java
public void configureWebServerFirewall(Proxmox proxmox, String node, int vmid) {
    try {
        // Enable firewall with restrictive default policy
        PveQemuFirewallOptionsUpdate options = PveQemuFirewallOptionsUpdate.builder()
                .enable(true)
                .policyIn("DROP")
                .policyOut("ACCEPT")
                .dhcp(true)
                .build();
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .updateOptions(options)
                .waitForCompletion(proxmox)
                .execute();
        
        // Create IP set for allowed management IPs
        PveQemuFirewallIpSetCreateOptions ipsetOptions = 
                PveQemuFirewallIpSetCreateOptions.builder()
                        .name("admin-access")
                        .comment("Administrative access IPs")
                        .build();
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .ipset()
                .create(ipsetOptions)
                .execute();
        
        System.out.println("Web server firewall configured");
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        e.printStackTrace();
    }
}
```

### Database Server with Restricted Access

```java
public void configureDatabaseFirewall(Proxmox proxmox, String node, int vmid, 
                                     List<String> allowedIPs) {
    try {
        // Enable firewall
        PveQemuFirewallOptionsUpdate options = PveQemuFirewallOptionsUpdate.builder()
                .enable(true)
                .policyIn("DROP")
                .policyOut("ACCEPT")
                .build();
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .updateOptions(options)
                .waitForCompletion(proxmox)
                .execute();
        
        // Create IP set for database clients
        PveQemuFirewallIpSetCreateOptions ipsetOptions = 
                PveQemuFirewallIpSetCreateOptions.builder()
                        .name("db-clients")
                        .comment("Allowed database client IPs")
                        .build();
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .ipset()
                .create(ipsetOptions)
                .execute();
        
        // Add allowed IPs
        for (String ip : allowedIPs) {
            PveQemuFirewallIpSetMemberCreateOptions memberOptions = 
                    PveQemuFirewallIpSetMemberCreateOptions.builder()
                            .cidr(ip)
                            .comment("Database client")
                            .build();
            
            proxmox.getNodes()
                    .get(node)
                    .getQemu()
                    .get(vmid)
                    .firewall()
                    .ipset()
                    .get("db-clients")
                    .addMember(memberOptions)
                    .execute();
        }
        
        System.out.println("Database firewall configured with " + allowedIPs.size() + " allowed IPs");
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        e.printStackTrace();
    }
}
```

## Firewall Management Helper

```java
public class FirewallManager {
    private final Proxmox proxmox;
    private final String node;
    private final int vmid;
    
    public FirewallManager(Proxmox proxmox, String node, int vmid) {
        this.proxmox = proxmox;
        this.node = node;
        this.vmid = vmid;
    }
    
    public void enableFirewall() throws ProxmoxAPIError, InterruptedException {
        PveQemuFirewallOptionsUpdate options = PveQemuFirewallOptionsUpdate.builder()
                .enable(true)
                .build();
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .updateOptions(options)
                .waitForCompletion(proxmox)
                .execute();
    }
    
    public void disableFirewall() throws ProxmoxAPIError, InterruptedException {
        PveQemuFirewallOptionsUpdate options = PveQemuFirewallOptionsUpdate.builder()
                .enable(false)
                .build();
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .updateOptions(options)
                .waitForCompletion(proxmox)
                .execute();
    }
    
    public void createIPSet(String name, String comment) 
            throws ProxmoxAPIError, InterruptedException {
        
        PveQemuFirewallIpSetCreateOptions options = 
                PveQemuFirewallIpSetCreateOptions.builder()
                        .name(name)
                        .comment(comment)
                        .build();
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .ipset()
                .create(options)
                .execute();
    }
    
    public void addIPToSet(String setName, String cidr, String comment) 
            throws ProxmoxAPIError, InterruptedException {
        
        PveQemuFirewallIpSetMemberCreateOptions options = 
                PveQemuFirewallIpSetMemberCreateOptions.builder()
                        .cidr(cidr)
                        .comment(comment)
                        .build();
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .ipset()
                .get(setName)
                .addMember(options)
                .execute();
    }
    
    public void removeIPFromSet(String setName, String cidr) 
            throws ProxmoxAPIError, InterruptedException {
        
        proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .ipset()
                .get(setName)
                .deleteMember(cidr)
                .execute();
    }
}
```

## Best Practices

### 1. Use IP Sets for Grouped IPs

```java
// Good - use IP sets
createIPSet("admin-ips", "Administrative IPs");
addIPToSet("admin-ips", "192.168.1.10/32", "Admin 1");
addIPToSet("admin-ips", "192.168.1.11/32", "Admin 2");

// Better management and reusability
```

### 2. Document IP Set Entries

```java
PveQemuFirewallIpSetMemberCreateOptions options = 
        PveQemuFirewallIpSetMemberCreateOptions.builder()
                .cidr("192.168.1.100/32")
                .comment("John's workstation - added 2025-01-06")
                .build();
```

### 3. Default Deny Policy

```java
PveQemuFirewallOptionsUpdate options = PveQemuFirewallOptionsUpdate.builder()
        .enable(true)
        .policyIn("DROP")  // Deny by default
        .policyOut("ACCEPT") // Allow outbound
        .build();
```

### 4. Test Firewall Changes

```java
public void testFirewallChange(Proxmox proxmox, String node, int vmid) {
    try {
        // Backup current settings
        PveQemuFirewallOptions current = proxmox.getNodes()
                .get(node)
                .getQemu()
                .get(vmid)
                .firewall()
                .getOptions()
                .execute();
        
        System.out.println("Current firewall state backed up");
        
        // Make changes
        // ... your changes ...
        
        // Test connectivity
        System.out.println("Test connectivity now...");
        
    } catch (ProxmoxAPIError | InterruptedException e) {
        System.err.println("Error during firewall test: " + e.getMessage());
    }
}
```

### 5. Use CIDR Notation

```java
// Good - CIDR notation
addIPToSet("allowed", "192.168.1.0/24", "Entire subnet");
addIPToSet("allowed", "192.168.1.100/32", "Single IP");

// Bad - missing CIDR
// addIPToSet("allowed", "192.168.1.100", "..."); // Will fail
```

## Limitations

Current firewall implementation:

- Firewall options management (get/update)
- IP Set management (create/delete/list)
- IP Set member management (add/update/delete/list)

Not yet implemented:

- Firewall rules management
- Aliases
- Security groups

These features are planned for future releases.

## Next Steps

- [VM Management](VM-Management) - Complete VM operations
- [Security Configuration](Security-Configuration) - Overall security
- [Access Control](Access-Control) - User permissions

