# HR Gaurav | Conviction HR

## 1. Move your existing data first
In the old CRM: Data > JSON backup. Keep that file.

## 2. Host it (GitHub Pages, free)
1. Unzip this folder.
2. On github.com, create an account, then a new **public** repository (e.g. `crm`).
3. Add file > Upload files. Upload every file from the folder (not the ZIP), then commit.
4. Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.
5. After a few minutes your address is `https://YOURNAME.github.io/crm/`.

## 3. Install on Android
Open that address in **Chrome** (not WhatsApp's viewer). Menu (three dots) > Add to Home screen > Install.
Open it once while online; after that it works offline.

## 4. Import your old data
Open the installed app > Data > Restore JSON or import Excel > choose the backup > check the preview > Import.

## 5. Back up and restore
Data > JSON backup (complete; use this to restore). Excel files are for reading and sharing.
Restore with the same file button. Keep a copy off your phone. Backups are not encrypted.

## Privacy
- GitHub stores only the app code. That code, including the app name, is publicly visible. Never upload a backup to the repository.
- Candidate data stays in this phone's browser storage. GitHub can see ordinary visit logs, such as your IP address.
- Clearing Chrome's site data or uninstalling the app may delete all records.
- Tapping WhatsApp sends that number and message to WhatsApp.
- Devices do not sync. Move data with a JSON backup.

## Updating
Upload the new files to the same repository and change `V` in service-worker.js. Keep the same address, or the app starts with an empty database.
