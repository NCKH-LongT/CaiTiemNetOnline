# NETVERSE 3D — Online Internet Cafe

**Language: [English](README.md) · [Tiếng Việt](README.vi.md)**

An experimental 3D browser game that simulates an online internet cafe with up to 500 configured PC stations, a third-person avatar, a shared world, virtual desktops and an art gallery. **500 stations is a configuration target, not a verified concurrent-player benchmark.** The original requirements are in [update.md](update.md), [update2.md](update2.md) and the [implementation plan](docs/UPDATE_PLAN.md).

Maintained by [NCKH-LongT](https://github.com/NCKH-LongT) and [truonglongkt2021](https://github.com/truonglongkt2021). Project-owned code and documentation are shared for **noncommercial research and study** under [PolyForm Noncommercial 1.0.0](LICENSE).

![NETVERSE world on desktop](docs/screenshots/desktop-world.webp)

## Architecture at a glance

| Component | Responsibility |
| --- | --- |
| `apps/web` | Next.js interface, 3D world, virtual PC and admin console |
| `apps/api` | Accounts, content, administration and PostgreSQL data |
| `apps/game-server` | Multiplayer room and real-time game state |
| `apps/voice-server` | Proximity voice signaling for WebRTC |
| `compose.yaml` | Gateway, services, PostgreSQL and Redis |

Docker Compose is the fastest way to run the pilot. Gemini, YouTube search and TURN are optional integrations that require your own configuration. See the [architecture and known limits](docs/ARCHITECTURE.md) and [service architecture plan](docs/SERVICE_ARCHITECTURE.md).

## Run locally with Docker

```bash
cp .env.example .env
# Change POSTGRES_PASSWORD and ADMIN_PASSWORD before starting.
docker compose --env-file .env config --quiet
docker compose --env-file .env up -d --build
docker compose --env-file .env up -d --force-recreate gateway
```

Open **http://127.0.0.1:18473/** to create a player account. The admin console is at **http://127.0.0.1:18473/admin**; use `ADMIN_USERNAME` and `ADMIN_PASSWORD` from your private `.env`. `.env.example` contains Turnstile **test keys** for local use. Before a public deployment, use your own real `TURNSTILE_SITEKEY` and `TURNSTILE_SECRET_KEY` pair and HTTPS.

Optional integrations:

- `GEMINI_API_KEY`: AI suggestions for world layout; admins still review each proposed object.
- `YOUTUBE_API_KEY`: YouTube Data API v3 search in the virtual PC. Without it, players can still open videos by URL.
- `VOICE_TURN_URL` and `VOICE_TURN_SECRET`: relay for networks where direct WebRTC peer connections fail.

Keep these keys on the API/server side, never in web source. The local admin credentials in `.env` are ignored by Git.

Check the services and code:

```bash
curl -fsS http://127.0.0.1:18473/health
curl -fsS http://127.0.0.1:18473/api/ready
curl -fsS http://127.0.0.1:18473/socket/ready
curl -fsS http://127.0.0.1:18473/voice/ready
npm run lint && npm run typecheck && npm test && npm run build
```

`docker compose --env-file .env down` stops the stack and retains player data and images in Docker volumes. Without Docker, run PostgreSQL and Redis as configured in `compose.yaml`, start `npm run dev:api`, `npm run dev:game`, `npm run dev:voice` and `npm run dev` in separate terminals, and use a reverse proxy for `/api`, `/socket` and `/voice` as shown in `infra/nginx/netverse.conf`.

## How to play

- Register with a unique username, full name and nickname. A new account starts with 60 minutes. **Save game** records position; the profile can upload an avatar and preview ten 3D characters before choosing one.
- On desktop, **W/A/S/D** move, **Shift** runs and **E** sits or stands. On mobile, use the movement joystick, **Run**, and **Sit at PC** when close to a seat. The camera follows the character. Station numbers identify PCs.
- Time is deducted only while sitting at a PC. When time runs out, the avatar moves outside; players can request or receive minutes from others through the Community tab. Name labels show remaining minutes, total online time and artist status.
- Each virtual PC has a desktop, wallpaper, browser, image album and top-art gallery. Uploaded images are compressed; a new wallpaper or drawing goes into that PC's album. Wallpaper, browser URL and album remain for the next player. Likes grant the artist ten minutes. An image can be removed after enough of the PC's users unlike it, subject to the minimum-voter rule.
- In Album or Top Art, click an image to enlarge it; close with ×, Esc or the backdrop. Clicking an author opens their profile and allows private chat when they are online.
- The virtual YouTube shortcut searches by song name or keyword when the server has a YouTube API key. TikTok accepts a video URL. Other HTTPS sites display in the PC frame only if their own iframe policy permits embedding.
- The Community tab lists online players and private conversations. Private chat is not retained on the server; received messages remain in the player's browser IndexedDB. Offline recipients do not receive messages. Chat images are compressed before sending.
- Admins manage players, stations, music, images and world objects. They can upload GLB/GLTF assets with source/license information, preview and place them, then publish. Gemini may suggest placements, but publication requires admin review.
- Community music uses direct HTTPS audio (MP3, OGG or a compatible stream) or uploaded MP3. YouTube/Spotify links can be saved as references, but are not hidden audio streams. Browsers may require a click before playing sound.
- Proximity voice has separate **Listen** and **Mic** controls. It uses WebRTC peer connections, a 12-unit radius and up to six peers per player. Microphone access needs a deliberate click and HTTPS; some networks need a TURN relay.

See the [illustrated player guide](tutorial.md) and the [Vietnamese README](README.vi.md) for more UI detail.

## Known limits and deployment

The current game server manages one room; its 500-PC/100-waiting-place configuration has not been load tested at that scale. Saved play time can differ by a few seconds after an abrupt process crash. Large 3D models may reduce frame rate. Voice has not been load tested for crowded rooms; some networks require TURN, and larger groups may eventually need an SFU. Local Docker binds to loopback by default; a public deployment needs HTTPS, real Turnstile keys and a reviewed reverse proxy. See [architecture](docs/ARCHITECTURE.md) and [Jenkins deployment](docs/JENKINS.md).

Do not treat the current asset list as blanket redistribution permission. Review the [asset license inventory](docs/ASSET_LICENSES.md) and [3D asset guide](NETVERSE_3D_ASSET_GUIDE.md) before publishing or reusing models. Admin-uploaded models live in a Docker volume and are not committed to Git.

## License and contributions

Original project code and documentation in this repository are available under [PolyForm Noncommercial 1.0.0](LICENSE) for noncommercial inspection, research, testing, modification and sharing. Commercial use requires a separate agreement with the rights holder via [NCKH-LongT](https://github.com/NCKH-LongT). This is a **source-available** license, not an OSI open-source license. Third-party libraries, 3D models, fonts and other assets keep their own licenses; the project license does not grant redistribution rights for them.

Issues and pull requests for reproducible bugs, documentation and player experience are welcome. Run `npm run lint && npm run typecheck && npm test && npm run build` before proposing code changes. Do not submit `.env`, API keys, player data or assets without redistribution rights.
