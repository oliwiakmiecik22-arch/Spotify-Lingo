# Spotify-Lingo

Spotify-Lingo is a collaborative project exploring language learning through music. The current frontend contains three onboarding screens. Song search and lyrics endpoints exist in a separate server, but the game code is not connected to the current frontend routes.

## Screens

Desktop and mobile views of the onboarding screen:

<img src="docs/images/spotify-desktop.webp" alt="Spotify-Lingo welcome screen on desktop" width="640"> <img src="docs/images/spotify-mobile.webp" alt="Spotify-Lingo welcome screen on a mobile device" width="190">

## Run locally

Use Node.js 20.19+ or 22.12+ and npm. To run the onboarding screens:

```bash
cd client
npm install
npm run dev
```

Open the local address printed by Vite. The onboarding screens do not require the server or a Jamendo key.

To run the separate API server, open another terminal:

```bash
cd server
npm install
```

Create `server/.env` with a [Jamendo developer client ID](https://developer.jamendo.com/):

```env
JAMENDO_CLIENT_ID=your_client_id
PORT=3001
```

Then run `npm start` in `server`. The server exposes `/api/jamendo/search` and `/api/jamendo/lyrics/:id`. Keep `.env` out of version control.

## Checks

From `client`, run `npm run lint` and `npm run build`. The server does not currently have an automated test suite.

## Project structure

- `client/`: React frontend built with Vite and React Router.
- `server/`: Express server with Jamendo API endpoints.

Spotify-Lingo is a team project; the current repository credits Oliwia-ui as lead developer.
