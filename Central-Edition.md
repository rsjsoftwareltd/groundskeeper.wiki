# Central Edition

The Central edition adds MAT hub-and-spoke aggregation to Groundskeeper,
giving a Multi-Academy Trust a single pane of glass across all member schools
-- without any school's data leaving its own network.

## How it works

Each school runs its own Groundskeeper instance as normal. The Central hub is
a separate Groundskeeper install (at the trust or IT team level) that schools
pair with. Once paired, the hub pulls a summary feed from each spoke school
on a regular schedule and aggregates them into a unified trust-level dashboard.

There is no cloud layer. The hub asks each school for its status directly, over
your existing network or VPN. School data stays within the trust's own infrastructure.

## What the hub shows

- **Trust overview** -- RAG status across all member schools at a glance
- **Per-school drill-down** -- click any school to see its category status, its open
  critical and warning issues, its agent totals and the connectors it has switched on
- **Cross-school alerts** -- critical events from any spoke surface at the hub
- **Version tracking** -- see which Groundskeeper version each school is running

## Setting up the hub

1. Install Groundskeeper on the server that will act as the hub (a trust-level
   server, or the IT team's existing Groundskeeper install).
2. Enter the trust's Central licence key under **Settings --> Licence**. The
   server becomes the hub as soon as the key is active -- there is no separate
   role to choose.
3. Under **Settings --> Organisation**, set this hub's address as schools
   should reach it (pre-filled from your browser's address bar), then
   add each school: its pairing bundle is generated in one step and
   carries that address. Share the bundle with the school.

## Pairing a spoke school

At each member school:

1. Open the school's **Central** page (`/mat`).
2. Paste the pairing bundle the trust gave you (it begins `GK-PAIR-V1:` and
   already carries the hub's address) into **Pairing bundle from hub**.
3. Click **Apply pairing**. This saves the hub's details. The hub then collects
   this school's status itself, and the school appears on the hub at its next check.

The school's own dashboard continues to work exactly as before -- pairing
lets the hub read the school's summary without changing anything for the local IT team.

## Licensing

Central is available as an annual subscription per trust group
(see [groundskeeper.rsjsoftware.com](https://groundskeeper.rsjsoftware.com)
for current pricing). Each school in the group holds its own Pro licence;
Central is a separate fee for the hub on top, so a group pays for each school's
Pro plus one Central.

## Requirements

- The hub must be able to reach each school's Groundskeeper over your network
  (direct or via site-to-site VPN): the hub contacts the schools, not the other
  way round. Nothing needs to be open to the internet.
- Keep every school on a current release -- the hub's views rely on what recent
  versions report.
- Windows Server 2022 at each site (the platform Groundskeeper is built and
  tested on).

## FAQ

**Can a school still use its own dashboard after pairing?**
Yes. Pairing is additive -- nothing changes for the local IT team.

**Does the hub store school data permanently?**
The hub caches a rolling summary feed from each spoke. Raw school data
remains on the spoke's own server.

**What happens if a spoke goes offline?**
The hub marks that school as unreachable and shows the last known status.
The spoke continues to function normally for its own IT team. Estate Agents
and Estate Cyber Essentials say why beside the school ("Not reached: ..."),
and the trust's overall Cyber Essentials posture is never green while a
school is not reached: it reads amber and says how many schools are missing.

**Can we add schools to the trust after initial setup?**
Yes. Add the school on the hub (**Settings --> Organisation**) and apply its
pairing bundle on the school's Central page, at any time.

_Last updated: 2026-10-16 (v0.191.2)_
