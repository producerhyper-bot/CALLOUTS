# pump.fun Callout Watcher

Watches pump.fun's "Callouts" feed (pump.fun/callouts) and posts every new
callout to a Discord channel via webhook, as they happen.

There's no official public API for the callouts feed, so this works by
polling the same request your browser makes when you have that page open,
using your own logged-in session. It's a polling bot, not truly instant
push — but at a 10-15s interval it'll feel real-time.

## 1. Find the real endpoint (one-time, ~2 minutes)

1. Log into pump.fun in Chrome/Firefox.
2. Go to https://pump.fun/callouts
3. Open DevTools (F12) → **Network** tab → filter by `callout`.
4. Refresh the page. Click the request that comes back with the JSON list
   of callouts (not an image/font/etc).
5. From that request, copy:
   - **Request URL** → this goes in `CALLOUTS_URL`
   - The `authorization` request header (if present) → `PUMP_AUTH`
     (include the word `Bearer` if it's there)
   - The `cookie` request header → `PUMP_COOKIE`
6. Right-click the request → Copy → "Copy as cURL" is a handy backup if
   you want to double check headers.

The `CALLOUTS_URL` already in `.env.example` is a best guess based on
pump.fun's known API structure — confirm it matches what you see in
DevTools before relying on it.

## 2. Run it locally first

```bash
pip install -r requirements.txt
cp .env.example .env
# fill in .env with the values from step 1, plus your Discord webhook URL
python bot.py
```

Watch the console output. On first run it silently records the current
feed as "already seen" (so you don't get spammed with the entire history)
then starts posting new callouts to Discord as they appear. Post a test
callout yourself (or wait for one) to confirm it fires.

If parsing looks wrong (missing coin symbol, PNL, etc.), the raw JSON gets
logged — send it to me and I'll fix up `parse_callouts()` in `bot.py` to
match the real field names.

## 3. Get a Discord webhook URL

In Discord: Server Settings → Integrations → Webhooks → New Webhook → pick
the channel → Copy Webhook URL. That's your `DISCORD_WEBHOOK_URL`.

## 4. Deploy to Railway (24/7)

1. Push this folder to a new GitHub repo.
2. In Railway: New Project → Deploy from GitHub repo → pick it.
3. Railway will detect `Procfile` and run `python bot.py` as a worker.
4. Add all the vars from `.env.example` under Railway's **Variables** tab
   (Settings → Variables), including `DISCORD_WEBHOOK_URL`.
5. Add a **Volume** mounted at `/data` (Settings → Volumes) so
   `seen_callouts.json` survives restarts/redeploys — otherwise every
   redeploy will re-notify the whole current feed once.
6. Deploy. Check the Railway logs — you should see
   `Starting up. N callouts already seen...` then new callouts streaming
   in as they happen.

## Notes / limitations

- Session tokens/cookies expire. If the bot suddenly stops working and logs
  `401`/`403` errors, go back to step 1 and grab a fresh `PUMP_AUTH` /
  `PUMP_COOKIE`, then update the Railway variables.
- This polls an undocumented, reverse-engineered endpoint — pump.fun could
  change its shape or block it at any time. Keep an eye on the Railway logs
  once in a while.
- Be reasonable with `POLL_INTERVAL_SECONDS` — going much below 10s risks
  getting rate-limited or flagged.
