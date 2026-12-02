# Caffeinate for Muxy

Keep your Mac awake from Muxy's top bar: for a set number of minutes or hours, until Muxy quits, or only while your AI agents are working.

![Caffeinate menu](screenshots/menu.png)

## Features

- **Minutes / Hours** — 5 to 55 minutes, or 1 to 24 hours, with a live countdown.
- **Until Muxy quits** — stays awake until you quit Muxy.
- **While agents work** — stays awake while any agent (Claude, Codex, Cursor, …) is working or waiting for you, and lets the Mac sleep once they all go idle, after a configurable buffer.
- **Allow display sleep** — keep the system awake but let the screen turn off, switchable during a session.
- **Settings** — a default session that can start when Muxy opens, the agent idle buffer, and notifications.
- **Notifications** — when a timed session ends, or agents go idle and your Mac may sleep again.
- The top bar cup fills while your Mac is being kept awake.

Sessions use macOS's built-in `caffeinate` command, so nothing else needs installing.

## Permissions

| Permission | Why |
| --- | --- |
| `commands:exec` | Starts, checks and stops the `caffeinate` process. Muxy asks once; choose **Allow & Remember**. |
| `agents:read` | Reads agent status for **While agents work**. |
| `panels:write` | Opens the menu from the top bar and updates the cup icon. |
| `storage:read`, `storage:write` | Remembers the current session and your settings. |
| `notifications:write` | Tells you when a timed session ends or agents go idle. You can turn this off in Settings. |

## Notes

- Commands run on the project's server, so with a remote project open, `caffeinate` runs on that machine rather than your Mac.
- Quitting Muxy ends the session. If Muxy restarts and is back within 30 seconds, the session resumes, with timers continuing from the time left.

## Development

```bash
npm run build                       # writes dist/
muxy extension dev .                # load, build and reload on save
```
