# Spotify-Lingo

A collaborative educational project exploring language learning through music. This repository is a fork of [Oliwia-ui/Spotify-Lingo](https://github.com/Oliwia-ui/Spotify-Lingo).

The onboarding uses Spotify branding and performer imagery. This repository does not establish an official Spotify affiliation or image licensing; review both before public promotion.

## Current state

The React client currently routes to three onboarding screens. The repository also contains game code and an Express server with Jamendo search and lyrics endpoints, but the game is not connected to the current client routes. API availability, lyric coverage and the end-to-end game have not been verified.

The commit history credits Oliwia Kmiecik with adding the onboarding screens and assets and resolving a merge to retain that version. Other code and contributions belong to the project contributors; the repository history provides the detailed record.

## Run locally

In `client/`, run `npm install` and `npm run dev`. To run the separate server, install dependencies in `server/`, configure `JAMENDO_CLIENT_ID` in a local `server/.env`, and run `npm start`. Do not commit credentials. The server defaults to port 3001.

React, React Router and Vite are used in the client; the server uses Node.js, Express and the Jamendo API. This is a work in progress, not a finished production service.
