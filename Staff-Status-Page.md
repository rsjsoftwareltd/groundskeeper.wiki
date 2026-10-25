# Staff Status Page

A calm page for teachers and other staff that answers "is the internet up? should my email be working?" in plain words. Each line says **Working**, **Having problems**, **Planned work** or **Not checked recently**, and when it was last checked. It never shows device names, addresses or error text.

## Where to find it

- **Signed in:** open `/staff-status` on the Groundskeeper address, as an admin, technician or SLT user.
- **Without signing in (optional, off by default):** as an admin, open the staff status page and use the box at the bottom, *Plain web page for staff desktops*. Tick it, choose a port (the default is 8480) and save. The page is then served at `http://<server name>:8480/`.

**Read this before switching it on.** That address is plain HTTP with no sign-in, so staff see no certificate warning, but anyone who can reach that port on your network can read it. What it shows is only whether services are working, a short message from IT, and planned work. If your firewall blocks the port, open it for the staff network only.

If Groundskeeper sits behind a reverse proxy that provides its HTTPS, give the staff page a different server name (a DNS alias) from the one people sign in on: a browser sends its sign-in cookie to every port of the same name, and the staff page is not encrypted.

## Putting it on staff desktops with Group Policy

1. In a GPO that applies to **staff** computers (not pupil computers), go to *User Configuration > Preferences > Windows Settings > Shortcuts*.
2. New > Shortcut. Action: Create. Location: Desktop. Name: *Is everything working?* Target type: URL. Target URL: `http://<server name>:8480/`.
3. Apply it only to staff, using an organisational unit or security group. **Do not apply it to pupil machines.**

## Message from IT

Admins can post a short message (up to 200 characters) shown above the lines for 1 hour to 3 days, for example "Printers in B block are off until 2pm."

## Planned work

A maintenance window (see [Maintenance Windows](Maintenance-Windows)) shows the matching line as *Planned work, until 14:00*. The window's name and devices are never shown.

_Last updated: 2026-10-25 (v0.193.4)_
