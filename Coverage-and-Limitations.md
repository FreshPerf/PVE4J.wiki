# Coverage and Limitations

This page helps you understand what PVE4J is already good at, what is only partially covered, and what is still outside its scope.

## Short Version

PVE4J is already very usable for common Proxmox automation, especially around virtual machines and task-driven workflows.

It is not a full Java mirror of every Proxmox VE endpoint yet.

## Best-Supported Areas

### QEMU Virtual Machines

This is the most complete area of the library.

You can already use PVE4J for:

- VM listing and creation
- lifecycle operations such as start, stop, shutdown, reboot, suspend, and resume
- reading config and pending changes
- cloning and migration
- template conversion
- disk resize, move, and unlink operations
- backup launch
- cloud-init helpers
- VNC helpers
- snapshot management
- guest agent operations
- QEMU firewall options, rules, and IP sets

### LXC Containers

Container support is solid for the main day-to-day workflows.

Included today:

- container listing and creation
- lifecycle operations
- config and pending changes
- network interface inspection
- feature checks such as snapshot or clone availability
- cloning and migration
- template conversion
- snapshot management

### Cluster and Pools

PVE4J also covers several useful cluster-wide workflows:

- cluster status
- next available VMID
- cluster resources, with optional filtering by type
- HA resource listing, reading, creation, deletion, and requested state changes
- pool listing, creation, update, deletion, and membership management

## More Limited Areas

### Storage

Storage support is currently focused on node-scoped inspection:

- list storages on a node
- read storage status
- list storage content
- read storage RRD data

This is useful for discovery and operational visibility, but it is not yet a broad storage administration surface.

### Access Control

Access support currently focuses on authentication and read access:

- ticket creation
- list and get users
- list and get groups
- list and get roles
- list ACL entries
- list and get authentication domains

It is useful for login flows and inspection, but not yet for full access administration.

## Not Covered Yet

Some larger Proxmox areas are still outside the current scope, for example:

- top-level storage APIs
- cluster firewall
- cluster SDN
- cluster backup and notification subsystems
- node network management
- node firewall management
- node disk management
- node services, certificates, and hardware subsystems

## When PVE4J Is a Good Fit

PVE4J is a strong choice if you want to build:

- Java automation for QEMU VMs
- Java automation for LXC containers
- orchestration around Proxmox tasks
- provisioning tools for common compute workflows
- internal platforms that need typed Proxmox access without manually building HTTP requests

## When You May Need Something Else Too

You may need additional direct API work if your project depends heavily on Proxmox areas that PVE4J does not cover yet, especially broader datacenter and node administration surfaces.

## Recommended Mental Model

Think of PVE4J today as:

- a fluent Java 21 Proxmox client
- very strong for compute automation
- good for common cluster and pool workflows
- intentionally partial outside the most practical automation paths

## Related Pages

- [Home](Home)
- [Getting Started](Getting-Started)
- [VM Management](VM-Management)
- [Container Management](Container-Management)
- [Cluster Operations](Cluster-Operations)
- [Storage Management](Storage-Management)
