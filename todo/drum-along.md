# Drum Along — Project Spec

A browser-based app that reads live MIDI input from a Roland TD-17 drum kit and syncs it with Spotify playback, matching songs to your playing tempo in real time.

---

## Project goals

- Build a compelling portfolio project targeting companies like Spotify or Strava
- Demonstrate real-time data processing, hardware integration, and multi-API orchestration
- Ship a working MVP first, then layer in AI-powered drum analysis in a future phase

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Framework | React + Vite | Fast setup, great for real-time state |
| MIDI | Web MIDI API (native Chrome) | No library needed, reads TD-17 over USB |
| Spotify playback | Spotify Web Playback SDK | Streams full tracks inside the app |
| Spotify data | Spotify Web API (REST) | Track metadata, recommendations, BPM |
| Auth | OAuth 2.0 PKCE flow | Client-side safe, no backend needed |
| Styling | CSS variables / plain CSS | Keep it simple for MVP |
| Hosting | Vercel (free tier) | One-command deploy, great for portfolio |

No backend required for Phase 1. Everything runs in the browser.

---

## Hardware setup

**Kit:** Roland TD-17

1. On the module: `SETUP → MIDI → USB Mode → VENDOR`
2. Connect USB-B cable from TD-17 to computer
3. Install Roland USB drivers if on Mac: https://www.roland.com/global/products/td-17/downloads/
4. Windows 10/11: drivers install automatically
5. Default MIDI channel: **10**

The kit transmits over USB as a standard MIDI device. No additional hardware needed.

---

## Phase 1 — MVP

### Core loop

```
User plays drums
    ↓
Web MIDI API captures Note On/Off messages (note number + velocity + timestamp)
    ↓
Rolling BPM calculated from kick/snare hit intervals
    ↓
Spotify /recommendations?target_tempo={bpm} called every N seconds
    ↓
Best match queued via /me/player/queue
    ↓
Dashboard updates in real time
```

### MIDI note map (Roland TD-17 defaults)

| Pad | MIDI Note |
|---|---|
| Kick | 36 |
| Snare (head) | 38 |
| Snare (rim) | 40 |
| Hi-hat (closed) | 42 |
| Hi-hat (open) | 46 |
| Hi-hat (pedal) | 44 |
| Crash 1 | 49 |
| Crash 2 | 57 |
| Ride (bow) | 51 |
| Ride (bell) | 53 |
| Tom 1 | 48 |
| Tom 2 | 45 |
| Floor tom | 41 |

### BPM detection logic

Use kick (36) and snare (38) hits to calculate tempo. Ignore hits faster than 200ms apart (ghost notes / doubles). Keep a rolling window of the last 8 inter-hit intervals and average them.

```js
// Pseudo-code
const MIN_INTERVAL_MS = 200;
const WINDOW_SIZE = 8;
let intervals = [];
let lastHitTime = null;

function onMidiMessage(note, timestamp) {
  if (note !== 36 && note !== 38) return;
  if (lastHitTime && (timestamp - lastHitTime) > MIN_INTERVAL_MS) {
    intervals.push(timestamp - lastHitTime);
    if (intervals.length > WINDOW_SIZE) intervals.shift();
  }
  lastHitTime = timestamp;
}

function getRollingBPM() {
  if (intervals.length < 2) return null;
  const avgInterval = intervals.reduce((a, b) => a + b) / intervals.length;
  return Math.round(60000 / avgInterval);
}
```

### Spotify API endpoints used

| Endpoint | Purpose |
|---|---|
| `GET /me` | Verify auth, get user profile |
| `GET /audio-features/{id}` | Get `tempo` (BPM) of current track |
| `GET /recommendations` | Fetch tracks matching `target_tempo` |
| `GET /me/player` | Get current playback state |
| `PUT /me/player/play` | Start or resume playback |
| `POST /me/player/queue` | Add recommended track to queue |

**Key recommendation params:**
```
GET /recommendations
  ?target_tempo={yourBPM}
  &seed_genres=rock         // or whatever genre user selects
  &min_tempo={bpm - 10}
  &max_tempo={bpm + 10}
  &limit=5
```

> **Note:** `GET /audio-features` was restricted in Spotify's late 2024 API changes. Verify availability for new apps at https://developer.spotify.com/documentation/web-api. The recommendations endpoint (which accepts `target_tempo` directly) remains available in development mode.

### Spotify auth setup

Use the **PKCE flow** — safe for client-side apps with no backend.

1. Create app at https://developer.spotify.com/dashboard
2. Add `http://localhost:5173/callback` as a Redirect URI
3. Required scopes:
   - `streaming` — Web Playback SDK
   - `user-read-email` + `user-read-private` — required by SDK
   - `user-modify-playback-state` — control playback, queue tracks
   - `user-read-playback-state` — read current track
4. Requires Spotify Premium on the user's account for SDK playback

### Dashboard UI (Phase 1)

Two-panel layout:

**Left panel — Spotify**
- Current track name, artist, album art
- Track BPM badge
- Progress bar + transport controls (via SDK)
- Live BPM match meter (your tempo vs. track tempo)
- % tempo match score

**Right panel — MIDI**
- Pad grid (kick, snare, hi-hat, crash, ride, toms)
- Each pad lights up on hit, shows last velocity + mini velocity bar
- Hit timeline: last 4 bars visualized as a bar chart

**Footer stats**
- Average BPM this session
- Consistency % (standard deviation of intervals)
- Total hit count
- Session duration

---

## Phase 2 — AI analysis (future)

Once the MVP is solid, layer in live drum coaching using the Anthropic API.

### What to capture and send

For each analysis window (e.g. every 8 bars), bundle:
- Array of MIDI events: `{ note, velocity, timestamp }`
- Current track metadata from Spotify: `{ name, genre, energy, danceability, tempo, time_signature }`
- Derived stats: rolling BPM, velocity averages per pad

### Analysis targets

| Feature | What to detect |
|---|---|
| **Ghost notes** | Soft snare hits (velocity < ~40). Are they consistent? Dropping out in busy sections? |
| **Fill placement** | Fills should land at 4/8 bar phrase boundaries. Is timing appropriate? |
| **Feel** | Are you rushing or dragging relative to the track grid? Micro-timing analysis. |
| **Dynamic range** | Velocity spread across pads — are you playing flat or with expression? |

### Anthropic API call (sketch)

```js
const response = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "claude-sonnet-4-20250514",
    max_tokens: 1000,
    messages: [{
      role: "user",
      content: `
You are a drum coach analyzing live MIDI performance data.

Track: "${track.name}" by ${track.artist}
Genre: ${track.genre} | Energy: ${track.energy} | BPM: ${track.tempo}

MIDI events from last 8 bars:
${JSON.stringify(midiWindow)}

Analyze:
1. Ghost note consistency (look for snare hits under velocity 40)
2. Fill placement relative to phrase boundaries
3. Whether the feel (timing micro-deviations) suits the song's character
4. One specific thing to improve

Keep feedback concise and practical — one paragraph max.
      `
    }]
  })
});
```

### Phase 2 UI additions
- Coaching panel below the dashboard
- Feedback card appears after each phrase (every 8 bars)
- Session summary at end: top 3 strengths, top 3 areas to work on
- History view: track improvement across sessions (requires adding a simple backend or localStorage)

---

## Project structure (suggested)

```
drum-along/
├── index.html
├── vite.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── components/
│   │   ├── SpotifyPanel.jsx       # Playback + BPM match
│   │   ├── MidiPanel.jsx          # Pad grid + hit timeline
│   │   ├── SessionStats.jsx       # Footer stats
│   │   └── CoachingPanel.jsx      # Phase 2: AI feedback
│   ├── hooks/
│   │   ├── useMidi.js             # Web MIDI API wrapper
│   │   ├── useBpmDetector.js      # Rolling BPM calculation
│   │   └── useSpotify.js          # SDK + REST API wrapper
│   └── utils/
│       ├── midiNoteMap.js         # TD-17 note number constants
│       └── spotifyAuth.js         # PKCE OAuth helpers
```

---

## Getting started

```bash
npm create vite@latest drum-along -- --template react
cd drum-along
npm install
npm run dev
```

Then open in **Chrome** (Web MIDI API requires Chrome or Edge).

---

## Resources

- [Spotify Web API docs](https://developer.spotify.com/documentation/web-api)
- [Spotify Web Playback SDK](https://developer.spotify.com/documentation/web-playback-sdk)
- [Web MIDI API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_MIDI_API)
- [Roland TD-17 MIDI implementation](https://static.roland.com/assets/media/pdf/TD-17_MIDI_Imple_eng01_W.pdf)
- [OAuth PKCE flow guide](https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow)
- [Anthropic API docs](https://docs.anthropic.com)
