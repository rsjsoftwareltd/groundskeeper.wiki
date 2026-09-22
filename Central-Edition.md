# Central Edition

The Central edition adds MAT hub-and-spoke aggregation to Groundskeeper,
giving a Multi-Academy Trust a single pane of glass across all member schools
-- without any school's data leaving its own network.

## How it works

Each school runs its own Groundskeeper instance as normal. The Central hub is
a separate Groundskeeper install (at the trust or IT team level) that schools
pair with. Once paired, the hub pulls a summary feed from each spoke school
on a regular schedule and aggregates them into a unified trust-level dashboard.

There is no cloud layer. All communication is direct, school-to-hub, over your
existing network or VPN. School data stays within the trust's own infrastructure.

## What the hub shows

- **Trust overview** -- RAG status across all member schools at a glance
- **Per-school drill-down** -- click any school to see its live feed
- **Cross-school alerts** -- critical events from any spoke surface at the hub
- **Version tracking** -- see which Groundskeeper version each school is running

## Setting up the hub

1. Install Groundskeeper on the server that will act as the hub (a trust-level
   server, or the IT team's existing Groundskeeper install).
2. During installation, or via **Settings --> Role**, set this instance to
   **Central Hub**.
3. Under **Settings --> Organisation**, set this hub's address as schools
   should reach it (pre-filled from your browser's address bar), then
   add each school: its pairing bundle is generated in one step and
   carries that address. Share the bundle with the school.

## Pairing a spoke school

At each member school:

1. Go to **Settings --> Role** and select **Spoke (MAT member)**.
2. Enter the hub's address and the pairing code provided by the trust.
3. Confirm pairing. The school will begin reporting to the hub.

The school's own dashboard continues to work exactly as before -- pairing
adds hub reporting without changing anything for the local IT team.

## Licensing

Central is available as an annual subscription per trust group
(see [groundskeeper.rsjsoftware.com](https://groundskeeper.rsjsoftware.com)
for current pricing). Spoke schools do not need separate Pro licences --
the Central licence covers the hub and all paired spokes.

## Requirements

- The hub must be reachable by spoke schools over the network (direct
  or via site-to-site VPN). No inbound internet access is required.
- Each spoke school must be running Groundskeeper v0.58.0 or later.
- Windows Server 2019 or 2022 at each site.

## FAQ

**Can a school still use its own dashboard after pairing?**
Yes. Pairing is additive -- nothing changes for the local IT team.

**Does the hub store school data permanently?**
The hub caches a rolling summary feed from each spoke. Raw school data
remains on the spoke's own server.

**What happens if a spoke goes offline?**
The hub marks that school as unreachable and shows the last known status.
The spoke continues to function normally for its own IT team.

**Can we add schools to the trust after initial setup?**
Yes. Pair additional spokes at any time from Settings on each new school.

_Last updated: 2026-09-22 (v0.180.23)_
