# free.play

208 free games. One site.

Plain HTML, no build step. Open `index.html` or turn on GitHub Pages for the `main` branch.

## How the site opens

1. The visitor pastes a link to any X post.
2. The visitor follows the account in `FOLLOW` (top of `data.js`).

Without X keys the site opens when the visitor comes back from X. That does not prove the follow.

## Turn on the real follow check (Vercel)

1. Make an app at https://console.x.com and buy credits. One check costs about $0.01.
2. In the app, turn on OAuth 2.0, type "Web App", permission "Read".
3. Callback URL: `https://YOUR-DOMAIN/api/callback`
4. In Vercel, open Settings, Environment Variables and add `X_CLIENT_ID` and `X_CLIENT_SECRET`. Never put them in this repo.
5. If the site has more than one domain, also add `SITE_URL`, for example `https://YOUR-DOMAIN`.
6. Redeploy. `/api/status` must show `"ready":true`.

To follow another account, change `FOLLOW` in `data.js` and add the same name as `FOLLOW` in Vercel.
If X does not answer, the visitor is let in.

## Change the games

- `HITS`: the 16 big tiles. Name, short line, official link, color.
- `GAMES`: the other 192 games. One game per line, pictures are in `g/`.
- `LINES`: the short lines above the headline, one for each slice of the banner.

## Credits

Names, logos and pictures of the games belong to their owners. This site is not connected to them. GTA VI is not free and is not on the site.
