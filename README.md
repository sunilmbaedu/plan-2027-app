# Plan app screens

A weekly task tracker with alarms for Android. The phone app loads its screens from `app/index.html` in this repository.

## Change something
1. Open `app/index.html` and press the pencil button.
2. Edit it. Colours are in the `:root` line near the top and in the `THEMES` list.
3. Press **Commit changes**.
4. In the phone app: **Setup > Check for update > Update now**. GitHub can take about 5 minutes to show a new version.

Keep the last script line that calls `Phone.ready()`. If a new screen cannot start, the app returns to its built-in screens.

## Undo a change
Open **History** on the file, open the last good version, and copy it back.

## Do not put here
Personal tasks, weight, the Google Sheet link, or `release.keystore`. This repository is public.
