# remind: a terminal task reminder

A single Bash script for adding tasks with due times, listing them, marking them done, and getting reminded both as a desktop popup and as a message in your open terminals.

Needs: `bash`, GNU `date` (standard on Linux), `cron` for automatic reminders, and optionally `notify-send` (package `libnotify-bin` on Debian/Ubuntu, `libnotify` on Fedora/Arch) for desktop popups.

## Install

```bash
mkdir -p ~/.local/bin
cp remind ~/.local/bin/remind
chmod +x ~/.local/bin/remind
# make sure ~/.local/bin is on your PATH (most distros already do this)

remind install-cron          # checks for due tasks every minute
echo 'remind due' >> ~/.bashrc   # show due/overdue tasks whenever you open a terminal
```

## Use

```bash
remind add "Buy milk" "in 30 minutes"
remind add "Call mom" "5pm"              # if 5pm has passed today, it means tomorrow
remind add "Submit report" "tomorrow 9am"
remind add "Dentist" "2026-12-24 14:30"
remind add "Read a book"                 # no due time

remind                # same as: remind list
remind list -a        # include finished tasks
remind done 2         # mark #2 done (several ids allowed)
remind undo 2         # reopen it
remind snooze 1 "+1 hour"
remind rm 3           # delete
remind clear          # delete all finished tasks
remind due            # just the overdue and due-within-the-hour tasks
```

In `list`, overdue tasks are red and tasks due within the hour are yellow.

Time formats are whatever GNU `date -d` accepts: `5pm`, `17:30`, `tomorrow 9am`, `next friday 10:00`, `+2 hours`, `in 45 min`, `2026-12-24 18:00`.

## How reminders work

`remind check` (run every minute by the cron entry) finds open tasks whose time has come and that haven't been announced yet. For each one it:

1. shows a desktop notification with `notify-send`, if installed, and
2. prints a red `⏰ Reminder` line, with a bell, to every terminal you're logged in on.

Each task is announced once. `remind snooze` re-arms it.

Turn off the terminal message with `REMIND_TTY=0`. Change the "due soon" window for `remind due` with `REMIND_SOON_MINUTES=30`.

Remove the cron job with `remind uninstall-cron`.

## Where data lives

`~/.local/share/remind/tasks.tsv` (or `$REMIND_DIR/tasks.tsv`). It's one tab-separated line per task (`id  status  due_epoch  notified  text`), so you can back it up, sync it, or edit it by hand.

## Troubleshooting

- **No popup from cron:** cron has no desktop session, so the script points `notify-send` at `/run/user/<uid>/bus` and `DISPLAY=:0`. That works on most GNOME/KDE/Xfce desktops. If yours differs, set `DBUS_SESSION_BUS_ADDRESS` in the crontab line.
- **`crontab: command not found`:** install `cron` (Debian/Ubuntu) or `cronie` (Fedora/Arch) and enable the service.
