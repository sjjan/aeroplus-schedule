# AeroPlus Schedule

Phone-first web app for pilots using AeroPlus: book aircraft, log flights and view the fleet.
Everything else is done in the AeroPlus (Servoy) web application.

- Single file: `index.html` (served with GitHub Pages)
- Talks to the AeroPlus Servoy REST API (`AeroPlusAPI`), default: staging over https
- Works offline; changes are queued and synced when the server is reachable
- Demo login: `test` / `test` (sample data, no server)
