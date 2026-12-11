# House Record

A local-first homeowner record prototype.

## Run it
Open `index.html` in a modern browser, or publish the folder using GitHub Pages.

## Features
- Equipment records with photo upload and preview
- Repairs, measurements, electrical circuits, emergency information
- Search, edit, delete, JSON export and import
- Responsive desktop and mobile layout
- Cancel closes without validation; required fields validate only on Save

## Important limitations
This prototype stores records in browser localStorage on the current device. It is not encrypted, does not sync between devices, and clearing browser data can erase records. Export backups regularly. Do not store sensitive information. Photo uploads are limited to 3 MB each. For production, migrate to a robust database and secure backup system.

## GitHub Pages
Repository Settings -> Pages -> Deploy from a branch -> Branch `main`, folder `/ (root)` -> Save. Wait for the published URL.
