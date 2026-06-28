# Backup and Restore

Groundskeeper keeps everything it needs in a small number of files on the
server. Backing up is mostly a matter of copying those somewhere safe; the
installer already preserves them across upgrades.

## What to back up

Everything lives under the install directory (default
`C:\Program Files\Groundskeeper`). The two files that matter are:

- **`config.yaml`** -- all your configuration: enabled connectors, their
  settings, and credentials. Sensitive values (API keys, passwords, tokens) are
  **encrypted at rest** using Windows DPAPI. The admin password hash and session
  key also live here.
- **`groundskeeper.db`** -- the SQLite database: feed history, cached summaries,
  connector state and other stored data.

Back up both together and you have everything. A scheduled copy to a separate
location (a file share, or your normal server backup regime via Veeam or
similar) is all that's needed.

## The DPAPI caveat -- important if you move servers

The encrypted secrets in `config.yaml` are protected using **Windows DPAPI**,
which ties the encryption to **the machine they were encrypted on**. This is a
good security property, but it has one consequence:

> A `config.yaml` restored onto a **different** machine will not be able to
> decrypt its stored credentials -- the encrypted values are only readable on
> the original server.

So:

- **Restoring onto the same server** (e.g. after a reinstall): everything works,
  including the encrypted credentials.
- **Moving to a new server:** restore `config.yaml` and `groundskeeper.db` to
  get all your non-secret configuration and history back, then **re-enter the
  connector credentials** once via Settings. Groundskeeper re-encrypts them to
  the new machine on save. (Your connector choices, thresholds and history carry
  over -- it's only the secret values that need re-entering.)

If you're planning a server migration and want to avoid re-entering everything,
note the credentials you'll need ahead of the move.

## Restoring

1. Install the same (or newer) version of Groundskeeper on the target server.
2. Stop the Groundskeeper service.
3. Copy your backed-up `config.yaml` and `groundskeeper.db` into the install
   directory, replacing the fresh ones.
4. Start the service.
5. If you've moved to a **new** machine, open **Settings** and re-save each
   connector's credentials (see the DPAPI note above).

## Upgrades preserve your data automatically

You don't need to back up specially before an upgrade: running a newer
`GroundskeeperSetup.exe` over an existing install **preserves `config.yaml`,
`groundskeeper.db` and your licence** automatically. The installer detects the
existing install and shows an "Update" flow rather than a clean install. A
backup is still good practice, but the upgrade itself is non-destructive.

## Suggested routine

- Include the Groundskeeper install directory in your existing server backup
  job, or schedule a copy of `config.yaml` + `groundskeeper.db` to a file share.
- Keep at least one copy off the server itself.
- Test a restore once, onto the same machine, so you know the process before you
  ever need it in anger.

## See also

- [Getting Started](Getting-Started) -- installation and upgrades.
- [Troubleshooting & FAQ](Troubleshooting).