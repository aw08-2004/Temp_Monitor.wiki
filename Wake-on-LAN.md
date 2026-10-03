# Wake-on-LAN

Power on a sleeping machine from the console: from the machine's **Network** tab, the Devices
bulk bar, or automatically when a maintenance window opens.

## Peer relay

A broadcast from the hub only reaches the hub's own network segment. So the hub picks an **online
managed machine on the same subnet** as the target and has *its* agent send the magic packet (UDP 9
to the subnet broadcast). This works across sites and VLANs without router changes.

The hub's own broadcast (`wake.hub_broadcast`) is a **fallback only**, used when no peer is awake
**and** the hub can prove it is on the target's subnet.

Subnets come from adapter data each agent reports (MAC, IPv4, prefix, link, type, wake
permission), never from the address the hub sees, which would be the site's NAT.

## States

A wake is an *attempt*. Nothing acknowledges a magic packet.

| State | Meaning |
|---|---|
| `pending` | Waiting for an awake peer on the subnet (survives across ticks) |
| `relaying` | A `wake_machine` command is queued at a peer |
| `sent` | The packet went out. **Not** success |
| `awake` | The target checked in *after* the packet. The only success |
| `already_awake` | It was already on |
| `no_relay` | Nobody awake on that subnet before the deadline |
| `no_answer` | Packet sent, machine never checked in |
| `unwakeable` | Refused before sending, with the reason |

## Preconditions

The Network tab lists every reason a machine cannot be woken: no wired adapter, Wi-Fi only, no
address on record, wake disabled on the NIC, or **Windows Fast Startup** (which breaks
wake-from-off on many machines).

**Fix wake settings** enables the NIC's "allow this device to wake the computer", sets the driver's
`*WakeOnMagicPacket`, and turns Fast Startup off. The firmware side is a BIOS setting. See
[[Packages and Patching]].

## Scheduled waking

With `wake.auto_wake_targets` on, the deploy and firmware schedulers wake offline targets when a
maintenance window opens. Off by default.

## Permissions

Reading adapters and diagnosis needs `view`. Waking, preparing and cancelling need
`issue_commands`. Both also require the machine in scope.
