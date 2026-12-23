# The Becoming Edition

A responsive, installable personal-growth PWA for iPhone and iPad.

## Included
- Today dashboard with daily tasks, water check-in, mood, and notes
- Daily habits and editable habit list
- Character standards and reflection prompts
- Brain Stack knowledge library and vocabulary journal
- Weekly priorities and monthly reflections
- Local autosave, JSON backup export/import
- Optional private cloud sync using Supabase Auth + Row Level Security
- PWA manifest and service worker

## Important: local saving vs. cross-device sync
The app saves on the current browser/device immediately. To sync between iPhone and iPad, host the app over HTTPS and configure a Supabase project.

## Set up cloud sync
1. Create a Supabase project.
2. Open the SQL Editor and run `supabase-schema.sql`.
3. In Project Settings -> API, copy the Project URL and the `anon` / publishable public key.
4. Open the app, go to Settings, paste the URL and public key, then choose Create account.
5. Confirm the email if Supabase asks, then sign in on both devices using the same account.

The app uses Supabase's public client key only. Never paste a Supabase service-role key into the app.

## Publish and install
1. Upload the contents of this folder to a static HTTPS host (for example, a static-site hosting service).
2. Open the deployed HTTPS address in Safari on iPhone and iPad.
3. Use Share -> Add to Home Screen.
4. Open the new Home Screen icon.

For reliable offline use, open the app online once so the service worker can cache its app files. Cloud sync requires an internet connection.

## Backups
Use Settings -> Export backup regularly. Import backup can restore a previous JSON export. Keep backups somewhere private.

## Notes
- This is a starter app project, not yet published or hosted.
- Cloud sync is optional and requires your own Supabase project and hosting.
- Local data is stored in browser storage. Clearing Safari website data can remove local-only data, so export backups.
- Do not store passwords, payment card details, or highly sensitive personal information in journal entries.
