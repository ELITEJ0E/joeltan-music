# JOEL TAN | Afterglow

A lightweight responsive artist landing page with a seamless procedural animated night sky, release spotlight, searchable discography, sharing, and reduced-motion support. No frontend dependencies.

## Deploy to Vercel
Import this repository in Vercel. Framework preset: Other. No build command. Serve the repository root; api/releases.js is a Vercel Node function. Do not commit secrets.

## Live Spotify sync
Create a Spotify developer app if eligible. In Vercel project settings, set SPOTIFY_CLIENT_ID, SPOTIFY_CLIENT_SECRET, and SPOTIFY_ARTIST_ID (the 22-character ID in your verified Spotify artist profile URL). Redeploy. The server fetches the artist's albums/singles, sorts newest first and caches for 30 minutes. Existing visitors refresh every 30 minutes. Spotify API permissions and availability apply; new developer accounts may require Premium. The page works without credentials using a clearly labeled selected-release fallback. Fallback tiles link to the existing Linktree unless a specific known URL is provided. The fallback is not a complete verified catalog. Check the artist ID before enabling sync to avoid mixing artists with the same name. The integration is not a pre-save service and does not automatically discover LANDR promo URLs or Apple Music IDs. Add verified social links in index.html and release-specific overrides in app.js as needed. The original Linktree remains unchanged.

## Local development
`npm run check` syntax-checks JavaScript. Use `npx vercel dev` for the API and static site locally with your own credentials. Spotify artwork is displayed unmodified and linked to its corresponding release. Animated background colors are chosen by title rules rather than analysis of Spotify artwork or audio.
