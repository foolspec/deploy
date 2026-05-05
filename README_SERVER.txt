CVP License Server V84

Run:
  node server.js

Private dashboard:
  http://localhost:8787/admin

Default dashboard password:
  larplet-admin

Change password:
  ADMIN_PASSWORD="yourpass" node server.js

Extension validation route:
  POST http://localhost:8787/validate

New in V84:
- Create custom keys or generate 1-100 random keys from dashboard
- Delete keys from dashboard
- Keep kick/revoke, expiry, reset browser, duplicate alerts, GeoIP, user/customer, notes

Keep keys.json, used.json, and geo_cache.json private.
