# FieldBook

An offline military notebook for daily office work: notepad, to-do list, pending work register, calendar with schedule, instructions from CO / 2IC / others, and checklists.

**Works fully offline.** After the first visit, FieldBook needs no internet. All entries are stored only on your own device, inside the app. Nothing is sent to any server, and this repository holds only the app's code, never anyone's entries.

> Keep classified information out of this app.

## Install

Open the site link (GitHub Pages) once while online, then:

- **iPhone / iPad (Safari):** tap **Share → Add to Home Screen**. Always open FieldBook from the home-screen icon. On iPhone, the home-screen app and a Safari tab keep separate data.
- **Android (Chrome):** tap the **⋮ menu → Install app** (or *Add to Home screen*).
- **Laptop (Chrome / Edge):** click the **install icon** in the address bar.

## Backups

Your entries live only on that device. Deleting the app, clearing browser data, or losing the phone removes them. Use **Backup → Save backup file** regularly (FieldBook reminds you after 7 days) and keep the file on your laptop or a pen drive. **Open backup file** restores it on any device.

## Updating the app

After changing any file, edit `VERSION` in `sw.js` (for example `fieldbook-v2`) so installed copies pick up the new version the next time they open online.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Keeps the app working offline |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `icons/` | App icons |
| `fonts/` | Barlow fonts (SIL Open Font License) |
