# Kitchen Crawl Online — hosting guide

Current release: 0.5.3. For gameplay and update notes, see README.md.

## Local setup

Use Node.js 22 or newer. From the project folder:

```bash
npm install
npm start
```

Open the local address printed by the server. The default port is 3000. The start command automatically builds the bundled HTML before running the HTTP/WebSocket server.

## GitHub folder structure

Extract the distribution ZIP. Upload the contents of kitchen-crawl-online, preserving the public and test folders. Do not upload only the ZIP or flatten the folders.

```text
package.json
build.cjs
server.cjs
lobby.cjs
render.yaml
README.md
HOSTING.md
public/
    index.html
    game.js
    coop.js
test/
    coop.test.cjs
    page.test.cjs
    transport.test.cjs
```

## Render deployment

Create a Web Service connected to your repository and deployment branch. Do not choose Static Site if you want multiplayer.


| Setting           | Value                                         |
| ----------------- | --------------------------------------------- |
| Root Directory    | Blank when package.json is at repository root |
| Build Command     | npm install                                   |
| Start Command     | npm start                                     |
| Health Check Path | /health                                       |
| NODE_VERSION      | 22                                            |
| NODE_ENV          | production                                    |


Render provides PORT automatically. The server reads it; do not manually override it. If the project is nested inside a repository folder, set Root Directory to that folder instead.

Use one server instance: room state is held in memory and there is no multi-instance coordination. Restarting or redeploying disconnects active sessions. Deploy between games, then have both players refresh to load the same client version.

The service serves both the game and its WebSocket relay from the same origin. No separate frontend API key, database, domain variable, or login secret is needed. Separate frontend hosting requires additional client/server configuration; merely adding an environment variable will not connect it.

## Custom domain

In Render, add the domain under your service's Settings → Custom Domains. At your domain provider, add the exact DNS records Render specifies, then wait for verification and HTTPS certificate provisioning. A play subdomain usually uses a CNAME, but use Render's current instructions for the exact record and target.

No game-code change is required for a same-origin custom domain. Browser saves are origin-specific: progress on the old Render address does not automatically transfer to the custom domain.

## Testing and build

```bash
npm run build
npm test
```

The real HTTP/WebSocket integration test requires the ws dependency from npm install. Other tests use a mocked DOM and simulated clients. These do not replace browser/mobile visual QA, Internet multiplayer testing, or balance playtesting.

## Updating to v0.5.3

Upload the full extracted project contents, including lobby.cjs and both public JavaScript files. npm start rebuilds the inline HTML, but public/index.html must still be included. Redeploy/restart, then refresh both players' browsers and create a new room. Existing live sessions do not migrate. This update changes the input protocol; do not mix versions.

No extra environment variables or larger RAM allocation are required by this update. This is not a guarantee that 512 MB is sufficient for every concurrent load. Check actual CPU/memory metrics before changing the service plan. Guest movement prediction and compact snapshots reduce avoidable lag, but cannot fix distant server regions, slow connections, or a throttled host browser.

## Operational limits

* Two players per room; no account system, matchmaking, or mid-run reconnect.
* The host browser runs the simulation and must remain active. This is not cheat-proof competitive networking.
* Each browser shows standard rooms in full, and renders a local follow camera only in larger rooms. Camera positions are not shared player state.
* Completion marks and settings save locally in each player's browser. There are no permanent stat upgrades or token rewards in v0.5.1.
* The missing public/index.html error means the deployed folder structure or Render root directory is incorrect; the build expects that source file to already exist.

### v0.9.0 endgame update

This release uses snapshot protocol 6 for optional boss arenas and new enemies. Deploy the complete project and refresh both clients before creating a fresh room. Existing runs do not migrate. Browser-saved completion marks remain compatible.

### v0.9.1 synergy update

Snapshot protocol 7 carries new projectile effects and personal synergy counters. Deploy all files together, refresh both clients, and create a fresh room. Existing boss completion marks remain compatible.

### v0.10.0 boss expansion

Use snapshot protocol 8. New lane/cone hazard geometry and boss projectile skins require both players to refresh after the full project is deployed. Start a new room; mixed protocol versions are rejected. Existing browser completion marks remain compatible.

## v0.13.0 deployment note

Deploy the full project, not just `game.js`: `npm run build` refreshes the self-contained HTML. Network protocol 11 requires both players to refresh and start a fresh room. Curses, food-truck trades and recap PNG export need no database or new environment variables. Daily runs and leaderboards are deferred. This package has not been pushed or deployed automatically.

## v0.14.0 combat update

Deploy the full project and refresh both browsers before starting a new co-op room. Snapshot protocol is now 12; older clients are rejected. Saved couriers, recipes, mastery and completion marks remain compatible. No new environment variables or assets are required. This release has not been deployed automatically.


## v0.15.0 — Know Your Enemy and local solo checkpoints

Deploy the full project and rebuild with `npm run build`. Both co-op players must refresh and create a new room: snapshot protocol is now 13. No database, assets, packages or environment variables were added.

Solo checkpoints, enemy discoveries and team defeat counts use browser local storage. Continue works only in the same browser profile at the same site/origin; changing domain, scheme or port, clearing site data, private browsing, or using a different device can make them unavailable. Standalone file storage behavior depends on the browser. These are not cloud saves. Existing courier unlocks, completion marks, mastery, collections and settings keep their prior keys.

Solo saves occur only in safe rooms. Reloading during combat returns to the last safe-room checkpoint. Starting a new solo expedition replaces that checkpoint; completed/defeated solo runs clear it when storage is available. Co-op is not saved. Practice does not overwrite the solo save or change progression. Malformed/incompatible checkpoint data is rejected, and storage write failures are reported.

This package has not been pushed or deployed automatically. Browser/mobile visual checks, live-network testing and human balance playtesting remain pending.


## v0.15.1 interface refresh

Deploy/rebuild the complete project as usual. No new dependencies, environment variables or network changes. Existing v0.15.0 local solo checkpoints are intentionally compatible. Refresh the browser to load the redesigned interface. This package has not been pushed or deployed automatically.


## v0.16.0 progression reset

Deploy the complete project and rebuild normally. Snapshot protocol is 14: refresh both co-op browsers and create a new room. No dependency or environment changes.

IMPORTANT PLAYER NOTICE: Previously earned couriers are intentionally re-locked (Rook stays available). New unlock/ending counters start fresh; old v1 unlock data is not imported. Completion marks, mastery, collections, field guide and settings remain. Old mid-run checkpoints cannot resume, so finish or abandon old runs before updating. New runs start at the floor-3 finale and deeper campaigns unlock through endings. In co-op the host sets the route; each browser saves its own ending credit.

Nothing was automatically pushed or deployed.


## v0.17.0

Rebuild and deploy the complete project normally; refresh both co-op browsers for matching artwork and audio feedback. Protocol 14 is retained. No dependency or environment changes. v0.16 safe solo checkpoints and earned progression are preserved; no new character reset. New combat accessibility/audio settings are browser-local. Nothing was automatically pushed or deployed.


## v0.17.1
Deploy the complete rebuilt project and refresh both co-op clients to see directional animation. Protocol 14 and current progression are retained. Safe 0.16.0/0.17.0 checkpoints remain accepted. No environment changes or automatic deployment.


## v0.18.0
Deploy the complete rebuilt project and refresh both clients. Protocol 14 is retained, with no dependency/environment changes. Safe checkpoints from 0.16.0 through 0.17.1 remain accepted and progression is preserved. All artwork is embedded; no asset hosting needed. No automatic deployment performed.


## v0.18.1
Deploy the full project and refresh both co-op clients: protocol 15 enforces the shared unique-item rules. No environment or dependency changes. Mobile alpha remains separate. No deployment performed.
