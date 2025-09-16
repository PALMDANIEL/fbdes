ADMIN CMS - persistence instructions

This project includes a lightweight admin interface at route '/admin' that:
 - loads `assets/content.json` (the content source)
 - lets you edit page text and download the updated JSON (content-updated.json)

Because Angular apps are static on the client, editing via the admin UI does not persist to the project source automatically.
To persist changes into the actual project files, follow these steps:
 1. Use the Admin UI to edit and click "Télécharger JSON modifié" to get content-updated.json
 2. Replace `src/assets/content.json` in the project with this file (or manually update the relevant component .html files).
 3. Rebuild the Angular project (`ng build`) to include updated content.

For full persistence, connect the admin UI to a backend (Node/Express + file write or a headless CMS). If you want, I can add a simple Express backend in the project to serve and persist content.json (requires running the backend).