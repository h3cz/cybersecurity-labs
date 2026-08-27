# Reclaiming a Retired NAS as an Isolated Proxmox Lab

> Scope: this is a defensive, authorized-home-lab writeup. It deliberately omits
> credentials, private addresses, hostnames, tokens, device identifiers, and any
> instructions for accessing systems you do not own.

## Goal

Repurpose an old NAS appliance with a broken vendor OS as a small VM/LXC learning
environment without putting production files or household services at risk.

This was not a first encounter with UGOS. A newer Ugreen NAS already handles the
production home stack. The retired box had an old, unhealthy boot state and entered
Linux emergency mode because of a duplicate filesystem mount. That made it a good
candidate for a clean lab role, not a reason to erase the old state recklessly.

## Threat model and guardrails

- Work only on hardware and networks you own or are explicitly authorized to manage.
- Keep original appliance storage and any data drives out of the install path.
- Do not use a lab host for production media, private photos, household automation, or
  credentials.
- Do not port-forward the hypervisor UI. Use a private overlay network or a management
  VLAN you control.
- Treat all guests as disposable until you have verified backups and restores.

## Architecture

| Component | Role |
|---|---|
| Original appliance eMMC | Preserved, untouched old vendor state |
| Dedicated empty NVMe | Proxmox host operating system and VM/LXC storage |
| Proxmox | Hypervisor and guest lifecycle management |
| Tailscale | Private remote management path |
| First guest | Unprivileged Debian LXC, no host mounts or public services |

## Build notes

### 1. Preserve before replacing

If a vendor appliance reaches emergency mode, record the visible error and stop.
Repeated recovery attempts can destroy useful state. In this case the screen indicated
a duplicate mount generated from the filesystem table, but the local root console was
locked. The safe response was a separate install drive, not a blind filesystem rewrite.

### 2. Install Proxmox on the dedicated drive

1. Download the Proxmox installer from its official source.
2. Write the ISO to a USB drive using a trusted imaging tool.
3. If the installer produces read or squashfs errors, rewrite the USB before blaming
   the target SSD.
4. Boot in UEFI mode and select **only** the blank NVMe as the install target.
5. Leave the onboard eMMC and every existing data drive untouched.
6. Use a stable management identity in your own network-management system.

For a small one-disk learning node, ext4/LVM is a reasonable simple start. Do not
select ZFS solely because it sounds more advanced; use it when you have planned for
its disk, memory, and redundancy model.

### 3. Patch and verify the host

After first boot:

1. Choose the Proxmox repository appropriate for the host’s subscription status.
2. Apply system and hypervisor updates.
3. Reboot after a kernel update.
4. Verify the management UI, the storage pools, and the private remote-access service.

An appliance dashboard saying "up" is not enough. Test the thing that users or
operators will actually rely on.

### 4. Use private management access

Join the host to Tailscale (or an equivalent private management plane). Access the
Proxmox interface through that private path. This keeps the hypervisor out of public
internet scans and avoids creating a router-port-forwarding exception for a lab box.

### 5. Start with one constrained container

Create an unprivileged Debian container with modest limits. The initial configuration
used two vCPUs, 2 GB RAM, and a small root disk, enough to learn without pretending a
small NVMe is an enterprise cluster.

Keep the first guest intentionally plain:

- DHCP or an intentionally managed private address;
- no production SMB/NFS mounts;
- no copied secrets;
- no externally reachable app;
- snapshots before risky changes.

Newer Debian releases can require Proxmox's documented `nesting=1` compatibility
option for clean systemd mount behavior. Enable it only when you observe the concrete
problem and record why it is needed. The container should remain unprivileged.

## Validation checklist

- [ ] Proxmox boot drive is the dedicated NVMe, not the original appliance eMMC.
- [ ] Original storage and data drives remain untouched.
- [ ] Host is patched and rebooted into the expected kernel.
- [ ] Management UI is reachable only through an intended private management path.
- [ ] Storage pools have adequate free space and are not being used for production data.
- [ ] First guest is unprivileged, has no host mounts, and starts cleanly.
- [ ] Snapshot/restore has been tested before adding valuable work.

## Lessons learned

The lesson is not "replace UGOS with Proxmox." The lesson is to separate a failed
appliance state from usable hardware, preserve what might still matter, and give a
recovered device a narrow role. A good cyber lab is not just a collection of tools;
it is an environment designed to fail safely.
