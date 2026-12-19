# ShieldWall Records

The web page behind `/shieldwall web` in Elements: ShieldWall. Staff look up players' infraction records, pardon strikes and clear records in the browser, then Save applies the changes to the server.

## How it works

1. `/shieldwall web` (OP 3 and 4) packs the server's records, encrypts them, and uploads them to the relay.
2. Staff get a one-time link. The key that unlocks the data is in the link's `#` part, which browsers never send to any server, so the relay only ever holds unreadable data.
3. The page decrypts the records, staff pick pardons and clears, and Save sends them back encrypted, once.
4. ShieldWall picks the changes up from the relay and applies them right away.

Links expire after 15 minutes (`web_minutes` in `punish.toml`), lock to the first device that opens them, and close after Save.

## Files

- `index.html` - the records page (GitHub Pages)
- `relay/worker.js` - the relay (Cloudflare Worker)
- `relay/wrangler.toml` - the relay's Cloudflare settings
