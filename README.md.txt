# Pocket Option WebSocket Proxy

Browsers can't connect directly to `wss://api-spb.po.market` (origin/CORS).
This tiny Node service relays messages both ways:

```
Browser bot  <--ws--> this proxy  <--wss--> api-spb.po.market
```

The browser still sends its own `42["auth",{...}]` SSID — the proxy never sees
or stores your session.

## Deploy to Railway (2 minutes)

1. Push this `po-proxy/` folder to a new GitHub repo (or use Railway's "Deploy
   from local" via the CLI).
2. Go to https://railway.app → **New Project** → **Deploy from GitHub repo** →
   pick the repo.
3. Railway auto-detects Node, runs `npm install`, and runs `npm start`.
4. Open the service → **Settings** → **Networking** → **Generate Domain**.
   You'll get something like `po-proxy-production.up.railway.app`.
5. (Optional) **Variables** → add `PROXY_TOKEN` = some random string so only
   you can use the proxy.

Your WebSocket URL is:

```
wss://po-proxy-production.up.railway.app
# or with a token:
wss://po-proxy-production.up.railway.app/?token=YOUR_TOKEN
```

## Wire it into the bot

In the browser console on the app, run:

```js
localStorage.setItem("PO_PROXY_URL", "wss://po-proxy-production.up.railway.app");
location.reload();
```

If `PO_PROXY_URL` is set, `PocketOptionBot` connects through the proxy;
otherwise it tries `api-spb.po.market` directly (which will fail in a browser).

## Deploy elsewhere

Same code runs on Render, Fly.io, Replit, Heroku, a VPS, etc. — anywhere that
runs Node 18+ and exposes `process.env.PORT`.

## Local test

```bash
cd po-proxy
npm install
npm start
# then in the browser:
# localStorage.setItem("PO_PROXY_URL", "ws://localhost:8080")