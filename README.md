# nordic-run-live

Publik live-vy för NordicRunCoach. Följ Martins löppass i realtid: karta, puls, hastighet, tempo, distans och tid, och skicka hejarop som läses upp i hans hörlurar.

Sidan kräver ingen inloggning, men visar bara data när den öppnas med den privata live-länken (`?t=...`). Utan giltig token visas en låst vy.

- `index.html` – hela sidan (Leaflet + OpenStreetMap, Supabase RPC `nrc_get_live_run` och `nrc_send_cheer` med publik publishable key).
- Publicerad via GitHub Pages från `main`, rot.
