# Troubleshooting & FAQ

Common issues and questions. If something here doesn't cover it, ask in
[Discussions](https://github.com/ejjsoftware/groundskeeper/discussions).

## Installation & access

### My browser shows a security / certificate warning

This is expected. Groundskeeper serves the dashboard over HTTPS using a
**self-signed certificate** generated at install time, so browsers warn that
they can't verify it. On a self-hosted tool on your own network this is normal.

- For a one-off, click through the warning (Advanced -> proceed).
- To remove it on managed devices, the installer ships
  `tools\Trust-GroundskeeperCert.ps1`, which can be pushed via Group Policy to
  trust the certificate estate-wide -- handy for a wall display or shared
  machine where you don't want a warning every time.

### The dashboard won't load

Work through:

- **Is the service running?** Check the **Groundskeeper** Windows service is
  started (`services.msc`, or `sc query Groundskeeper`). The Start Menu folder
  also has a Stop Service shortcut; starting is via the service or a reboot.
- **Right address?** It's HTTPS on port 8443 --
  `https://<server-address>:8443` (not `http`, not port 8000).
- **Firewall:** if you're reaching it from another machine, make sure inbound
  TCP 8443 is allowed to the server on the local network.
- **Logs:** check the `logs` folder in the install directory for startup errors.

### I've forgotten the admin password

There is no self-service reset. Recovery is done on the server: remove the
stored password hash from `config.yaml` and restart the Groundskeeper service,
which returns you to the first-run password prompt. Your configuration and data
are untouched. (Keep the admin password somewhere safe to avoid needing this.)

## Connectors

### A connector shows an error

- Use the **Test** button on that connector's card in **Settings > Connectors**
  -- it exchanges the credentials and does a small live check, and the error it
  returns usually points straight at the cause (bad key, wrong region,
  unreachable host).
- Check the credential is current and has the permission level the connector
  needs (these are listed per connector on the [Connectors](Connectors) page).
- For the Windows-infrastructure connectors, confirm the relevant **RSAT
  feature** is installed and that Groundskeeper is running on a domain-joined
  server.

### I can only enable 5 connectors

That's the **Community** edition limit. **Pro** lifts it. Note that AI and the
Central hub don't count against the connector limit -- only actual connectors
do.

## Licensing

### My licence key won't activate

- Confirm the server can reach **`api.ejjsoftware.com`** over outbound HTTPS --
  that's where activation and the periodic heartbeat happen.
- If you requested a Community key, allow up to one business day for it to be
  emailed; activation is then automatic.
- If you already have a key, enter it under **Settings > Licence** (the "Already
  have a key?" link on the dashboard banner takes you there).
- Groundskeeper has a **7-day offline grace period**, so a brief loss of
  internet won't stop it working.

## Privacy & data

### Does my school's data leave the network?

No school monitoring data is stored externally. Groundskeeper runs on your
server and reads from your systems locally. The only outbound traffic is:

- The **licence heartbeat** to `api.ejjsoftware.com` (install identity and
  status -- no monitoring data).
- Periodic **version checks** to GitHub (to tell you when an update is
  available -- no monitoring data).
- If you enable a **cloud AI provider**, scrubbed monitoring context is sent to
  that provider. Local Ollama AI sends nothing. See [AI Features](AI-Features).

See the privacy notice on the marketing site for the full statement.

### Does Groundskeeper change anything on the systems it monitors?

No. Every connector is **read-only** -- Groundskeeper reads status and never
writes to, reconfigures or controls a monitored system.

## Agent (GKAgent)

### Do I need the agent?

No -- it's optional. The agentless connectors cover a lot on their own. The
GKAgent endpoint agent adds richer per-device detail (BitLocker, Defender,
firewall, pending reboots, SMART disk health, battery, crash events, local admin
audit, update compliance) by running on each endpoint and checking in to your
local Groundskeeper server. It's deployed separately via Group Policy.

### The agent version doesn't match the server

The agent shares the server's version number. If an endpoint shows an older
agent version, it simply hasn't been updated yet -- deploy the matching
`GKAgentSetup.exe` from the release. The agent only checks in to your local
Groundskeeper server, never to the internet.

## See also

- [Getting Started](Getting-Started)
- [Connectors](Connectors)
- [AI Features](AI-Features)
- [Backup & Restore](Backup-and-Restore)