# Dynamic Facilitation

A real-time facilitation tool for [Dynamic Facilitation](https://tobe.net/DF/) sessions. Captures contributions, surfaces what resonates, and builds collective synthesis — running entirely on your own machine or server. No cloud, no subscription, no data leaving your network.

---

## What is Dynamic Facilitation?

Dynamic Facilitation is a method for working with groups on complex, charged, or seemingly intractable problems. Rather than managing discussion through agenda and time-keeping, a facilitator captures contributions in four categories — problem statements, solutions, concerns, and data — allowing the conversation to move organically and build shared understanding over time.

This app brings that process online, enabling real-time participation across a room or across locations.

---

## Features

- **Four contribution boards** — Problem statement, Solutions, Concerns, Data — populated live by the facilitator
- **Chronological numbering** — every contribution is numbered in sequence across all categories, giving a full audit trail of the session
- **Real-time participant view** — participants see the boards update instantly on any device, via a shared link with no login required
- **Facilitator passphrase** — only the person with the passphrase can add contributions, star items, and control the harvest phase
- **Controlled harvest phase** — the facilitator opens the harvest when the room is ready; participants then mark what resonates and add written reflections
- **Resonance tracking** — facilitator sees how many participants resonated with each contribution
- **Synthesis notes** — space for both facilitator synthesis and individual participant reflections
- **Shareable links** — one link for participants (no passphrase), one for facilitators
- **Session persistence** — sessions survive restarts; data is stored locally as a JSON file
- **Self-hostable** — runs on any machine with Node.js; no external services required

---

## Quick start

### Requirements

- [Node.js](https://nodejs.org) 18 or higher

### Run locally

```bash
npm install
npm start
```

App runs at http://localhost:3000

### Development mode (auto-restart on file changes)

```bash
npm run dev
```

---

## Downloading for non-technical users

Pre-packaged downloads with one-click launchers are available on the [releases page](../../releases). Users unzip the folder and double-click a launcher file — no terminal required.

| Platform | File |
|---|---|
| Windows | `dynamic-facilitation-windows.zip` → double-click `Start Dynamic Facilitation.bat` |
| Mac | `dynamic-facilitation-mac.zip` → double-click `Start Dynamic Facilitation.command` |

The launcher checks for Node.js, installs dependencies on first run, starts the server, and opens the browser automatically.

> **Mac note:** On first run, macOS may block the `.command` file as it is from an unidentified developer. Right-click the file and choose **Open** to proceed. You only need to do this once.

---

## How a session works

1. Facilitator visits the app and creates a session with a title and passphrase
2. A unique session ID is generated (e.g. `abc12345`)
3. The facilitator shares `/session/abc12345` with participants — no passphrase needed to join
4. The facilitator captures contributions live; participants see the boards update in real time
5. When the room is ready, the facilitator opens the harvest phase
6. Participants mark contributions that resonate with them and add written reflections
7. The facilitator sees all resonances and reflections, and captures synthesis notes

---

## Self-hosting on a server

For permanent or organisational deployments, the app can run on any VPS or internal server.

### Ubuntu / Debian

```bash
# Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Clone the repo
git clone https://github.com/yourusername/dynamic-facilitation.git
cd dynamic-facilitation
npm install

# Keep the app running with PM2
npm install -g pm2
pm2 start server.js --name "df-app"
pm2 save
pm2 startup
```

### Custom port

```bash
PORT=8080 npm start
```

### Nginx reverse proxy

To run on port 80 or 443 (recommended for shared access):

```nginx
server {
    listen 80;
    server_name yourserver.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### HTTPS

Strongly recommended for any session involving sensitive material:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourserver.com
```

### Local / office network

Run `npm start` on any machine on the network and share the local IP:

```
http://192.168.x.x:3000/session/SESSIONID
```

---

## Session data

Sessions are stored in `sessions.json` in the app directory.

**Back up a session:**
```bash
cp sessions.json sessions.backup.json
```

**Clear all sessions:**
```bash
rm sessions.json
```

The file is plain JSON and human-readable if you need to inspect or extract data manually.

---

## Security

- **Passphrases protect facilitator controls only.** Session content is visible to anyone with the session link. If the conversation is sensitive, run the app on a private or VPN-only network.
- **Session IDs are random 8-character strings.** This is sufficient for internal use. For public-facing deployments, consider adding authentication middleware.
- **No data leaves your machine.** There are no analytics, telemetry, or external API calls of any kind.

---

## Stack

| Layer | Technology |
|---|---|
| Server | Node.js + Express |
| Real-time sync | WebSockets (`ws`) |
| Session storage | JSON file on disk |
| Frontend | Vanilla HTML/CSS/JS |
| Session IDs | `nanoid` |

No database to install. No framework to configure. The entire backend is a single `server.js` file.

---

## Contributing

Issues and pull requests are welcome. If you are using this in a facilitation practice and have feedback on the workflow, that is especially valuable — open an issue and describe your context.

---

## Licence

MIT — free to use, modify, and distribute.
