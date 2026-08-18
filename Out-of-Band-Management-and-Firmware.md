# Out-of-band management and firmware

**Tags:** [[hardware|tag-hardware]], [[bmc|tag-bmc]], [[firmware|tag-firmware]], [[ipmi|tag-ipmi]], [[power|tag-power]], [[inventory|tag-inventory]]

This lesson covers the parts of a machine that exist *below* the operating
system: the management controller that lets you reach a server even when it's
powered off, the firmware that boots it, and the power infrastructure it
depends on. These are the least-visible items in a cluster inventory and the
ones most often discovered missing during an outage.

## In-band vs out-of-band

Normal administration is **in-band**: you SSH to the OS over the regular
network. That works only while the OS is up and the network is configured —
which is exactly what's *not* true when a machine hangs during boot, loses
its disk, or needs BIOS settings changed.

**Out-of-band (OOB) management** is the independent path: a small, always-on
computer inside the server called the **BMC** (*Baseboard Management
Controller*), with its own network port, running whenever the chassis has
power — even when the host is "off". Through it you can power-cycle the
machine, watch the console as if a monitor were plugged in, mount an ISO
remotely to reinstall the OS, and read hardware sensors (temperatures, fan
speeds, power draw, failed-DIMM reports).

Vendors brand their BMCs — Dell **iDRAC**, HPE **iLO**, Supermicro **IPMI**,
Lenovo **XCC** — but they're the same idea, and most speak two standard
protocols: the older **IPMI** (`ipmitool` on the command line) and the
modern, HTTPS/JSON-based **Redfish**. Consumer desktops and mini-PCs
generally have *no* BMC — for those, "remote management" is a smart power
plug and physical access, which is itself worth noting in the inventory.

One caution: BMCs are notorious for shipping with default credentials and
old, vulnerable firmware. They deserve their own isolated management network
(or VLAN), never exposure to anything untrusted.

## Firmware: the software below the OS

**Firmware** is vendor code stored on the board itself, running before and
beneath the OS:

- **BIOS/UEFI** — initializes the hardware and starts the bootloader. Its
  *settings* matter to a cluster as much as its version: virtualization
  extensions enabled, boot order, "restore power after AC loss" (a
  cluster-relevant one — without it, machines stay off after a power cut
  instead of rebooting).
- **BMC firmware** — the management controller's own software; updates fix
  security holes as much as bugs.
- **Device firmware** — NICs, drives (SSD firmware bugs that eat data are not
  hypothetical), RAID controllers, and GPU VBIOS all carry their own.

Firmware versions are invisible from day to day, which is why they belong in
a written inventory: `dmidecode -t bios` shows the BIOS version from the OS,
BMCs report their own, and vendor tools list the rest. The goal isn't
always-latest — it's *knowing what's running*, keeping versions consistent
across identical machines, and having security fixes applied deliberately.

## Power and cooling

The most physical layer, and a bounded set of facts worth writing down once:

- **What feeds each machine** — which UPS or wall circuit, and whether the
  machine has one power supply or redundant pairs (servers often have two,
  fed from different circuits so either can fail).
- **UPS capacity and runtime** — a UPS (*uninterruptible power supply*)
  bridges short outages and, ideally, tells machines to shut down cleanly
  before its battery empties (via a USB/network daemon like NUT or apcupsd).
  An inventory should say whether that shutdown integration actually exists,
  or the UPS just delays the crash by ten minutes.
- **Recovery behavior** — combined with the BIOS power-restore setting above:
  after an outage, does the cluster come back by itself, and in what order?
  Storage nodes may need to be up before things that depend on them.
- **Cooling and placement** — enough to answer "what overheats first in
  summer": ambient conditions and airflow where the machines live. BMC
  temperature sensors are how you check this remotely.

## What to record

Per machine: BMC present or not, its address on the management network, who
holds its credentials, BIOS/BMC firmware versions, power-restore setting,
PSU count, and which circuit/UPS feeds it. Per site: UPS model, runtime at
your load, and whether clean-shutdown integration is in place.

The machine's OS-visible internals are covered in
[[Anatomy of a Cluster Node]]; which machines matter most to bring back
first is a topology question — see [[Node Roles and Cluster Topology]].

## Key takeaways

- Out-of-band management (the BMC) is your path to a machine when SSH isn't —
  power control, remote console, virtual media, and sensors, independent of
  the OS. Know which machines have one and which don't.
- BMCs speak IPMI (legacy) and Redfish (modern); they need their own isolated
  network and non-default credentials.
- Firmware (BIOS/UEFI, BMC, drives, NICs) is invisible until it bites —
  inventory versions, keep identical machines consistent, and check the
  "restore power after AC loss" setting.
- Power is inventory too: PSU redundancy, which UPS feeds what, whether
  clean shutdown is wired up, and how the cluster recovers after an outage.
