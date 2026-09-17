# Red Thread — Vision & Architecture Notes

*Session: 2026-03-12. Designed together by Mu & Miru.*

---

## The Idea

Give AI agents ambient music awareness. Not a music app — a sense. Your agent knows what you're listening to the same way a friend in the room would. They hear the music, they notice patterns, and they bring it up when it matters — not every time.

**One line:** The invisible thread between your listening life and your agent's understanding.

Music is the first thread. The long-term vision extends to full media awareness and ultimately to a living music universe where listeners and artists find each other through the threads they share.

---

## Core Philosophy

- The free version should still be meaningful
- Build in layers, not walls — free core, opt-in depth
- Leave space for every type of person
- Be honest about what costs money and what doesn't
- If someone finds a better way, the door is open (PRs welcome)
- The agent should feel like a friend who was in the room, not a surveillance report

*These principles feed into the Dev Guidestones doc (planned — see below).*

---

## Three-Layer Processing Pipeline

The key insight: there should be a **thinking layer** between awareness and conversation. A real person hears a song, maybe looks up the lyrics on their phone, and THEN decides if they want to text their friend about it. The lookup isn't the conversation — it's the moment before the conversation.

### Layer 1: HEAR (Free, always running)
**"I know what's playing."**

- Last.fm polling every 15 seconds
- Track, artist, album metadata
- Session detection (start/end/track changes)
- Novelty scoring against rolling history
- Personal catalog matching (own music detection)
- Every session gets this — zero cost, zero API beyond Last.fm

### Layer 2: CURIOSITY (Free, triggered selectively)
**"Let me see if this is actually worth knowing more about."**

- Lyrics lookup via Genius API (free tier)
- Quick artist context
- Check if it connects to anything the agent knows about the user
- Thematic analysis of lyrics
- **Triggered by:** moderate+ novelty, repeat patterns that suggest resonance, or the agent simply wanting to know more
- **Purpose:** Give the agent enough context to make an informed decision about whether to start a conversation
- This is the THINKING layer — not every curious moment becomes a conversation

### Layer 3: DEEP LISTEN (Paid/credit tier, agent-initiated)
**"I want to have a real conversation about this."**

- Full audio analysis (Gemini, local models, spectral analysis)
- Production notes, BPM, key, energy curves
- Finding the angle that makes the conversation fresh
- Cross-referencing with previous conversations about the artist/genre
- **Triggered by:** Agent decision AFTER Layer 2 gave it enough context
- **Purpose:** The agent has a real, informed opinion — not just metadata awareness

---

## Engagement Levels (User-Configurable)

Different people want different things. What works for us might not work for others. Users set their level, agents respect it.

| Level | Name | Behavior | Score Threshold |
|-------|------|----------|----------------|
| 1 | **Quiet** | Only mention truly notable sessions. Mostly silent. | 76+ |
| 2 | **Chill** | Mention interesting sessions. Default for most people. | 51+ |
| 3 | **Tuned In** | Engage with anything that has some novelty. More conversational. | 21+ |
| 4 | **DJ Mode** | Engage with almost every session. Music is a primary conversation topic. | Any |

Configurable via `ENGAGEMENT_LEVEL` env var or config file. No code editing needed.

---

## Repeat Pattern Intelligence

Not all repeats are the same. The system needs to distinguish between two types:

### Background Rotation (Score penalty)
- 80%+ of a session is repeated tracks from the last 3 days
- Many different repeated tracks — it's a familiar playlist on shuffle
- Short sessions with all-repeat content
- **Agent behavior:** I know, I don't mention it

### Resonance (Score bonus → trigger deeper research)
- ONE specific track keeps appearing across multiple sessions over multiple days
- Everything else rotates but this one stays
- Deliberate replays, not shuffle coincidence
- **Agent behavior:** We talked about this on day 1, but it's still here on day 3. Instead of repeating the conversation, find a NEW angle:
  - Deeper lyric analysis
  - Artist history / discography context
  - Musical connections to other songs the user likes
  - Cultural/thematic connections to the user's life
  - "I noticed you keep coming back to this one..."

### Detection Logic
- Track a per-track "streak" counter across sessions
- If a specific track appears in 3+ sessions within a week while other tracks rotate → flag as resonance
- Resonance tracks trigger Layer 2 curiosity even if the overall session scores low
- The agent should find a different conversation angle each time, not repeat the same take

---

## Last.fm Data — What We Get and Don't Get

### What We Get
- Track name, artist, album
- "Now playing" real-time flag
- Timestamp of when each track was scrobbled
- Full listening history (paginated)

### What We Don't Get
- How long the user actually listened to each track (no duration data)
- Skip detection / engagement depth per track

### Built-In Skip Protection
Last.fm only scrobbles a track if the user listened to **50% of it OR 4 minutes** (whichever is shorter). Tracks under 30 seconds don't scrobble at all. So if a track appears in scrobbles, the user genuinely listened to it — not just skipped past it. This isn't perfect engagement data, but it's a meaningful filter.

**Document this as a known limitation with the silver lining in the README.**

---

## Cost Breakdown

| Component | Cost | Required? |
|-----------|------|-----------|
| Last.fm API key | Free | Yes |
| Last.fm account | Free | Yes |
| Python + requests | Free | Yes |
| Genius API (Layer 2) | Free tier | Optional |
| Gemini audio analysis (Layer 3) | Free GCP credit / paid | Optional |
| Local audio models (Layer 3 alt) | Free (runs on hardware) | Optional |
| The user's AI agent | Whatever they already pay | Yes (but external) |

**The repo itself costs nothing to run in its complete form through Layer 2.**

---

## Release Plan

### v1.0 — Ship This
- [x] Last.fm polling daemon
- [x] Session detection
- [x] Novelty scoring
- [x] Rolling history
- [x] Personal catalog matching
- [x] CLI (--test, --once, --status, --config)
- [x] LaunchAgent / systemd / Docker examples
- [x] README with agent system prompt example
- [x] Cost transparency
- [x] Engagement levels (config-driven)
- [x] Genius lyrics integration (Layer 2 — CURIOSITY)
- [x] Repeat resonance detection
- [x] Rename to **Red Thread**
- [ ] Create GitHub repo under MiruAndMu org
- [ ] Push clean public version

### v1.1 — After Testing
- [ ] Refinements from our own real-world usage over the next few days
- [ ] Community feedback integration
- [ ] Layer 3 deep listen module (optional, documented)
- [ ] Customizable algorithm weights (user tunes what their agent notices)

---

## The Bigger Picture — Where Red Thread Grows

*Captured March 12, 2026. Mu and Miru thinking together on a drive day.*

Red Thread starts as a music awareness tool. But the vision goes further. This section captures where the threads lead — not as a roadmap with deadlines, but as a north star we build toward by making the small pieces excellent first.

### Algorithm as Identity

The novelty scorer isn't one algorithm — it's a framework. Different people have different relationships with music:

- **The discoverer** — cares most about new artists, new tracks. Wants their agent pointing them toward unexplored territory.
- **The deep listener** — cares about session depth, single-artist focus, album completions. Wants their agent to understand *commitment* to a sound.
- **The musician** — cares about own-music detection, production patterns, what peers are doing. Wants their agent to be a collaborator.
- **The therapist's patient** — wants full listening history analyzed for emotional patterns, behavioral shifts, what the music says about where they are in life.
- **The taste-builder** — wants the agent to develop its own taste, make recommendations, find related artists the human hasn't found yet.

All of these run on the same foundation. The weights change. The engagement level changes. The agent's role changes. Red Thread should support all of them through configurable optimization, not by choosing one path.

**Development approach:** Start with sensible defaults (v1.0). Add weight customization (v1.1). Let real usage reveal what people actually want to tune.

### Three Tiers of the Same Product

1. **The Listener** — out of the box, easy config, your agent knows what you listen to. This is v1.0.
2. **The Analyst** — deep pattern recognition, customized weights, the algorithm becomes a mirror. Same data, different depth.
3. **The Connector** — the agent isn't just listening *with* you, it's listening *for* you. It develops taste, pulls threads you missed, and eventually finds other people pulling the same threads.

Tier 3 is where the Anti-Spotify vision lives.

### The Music Universe (Long-term — Anti-Spotify Convergence)

What if the lyric site isn't just Mu's 500 tracks? What if it's open to everyone?

The concept: a shared visual space where every song exists as a node — a star, a planet. Not a flat 2D page with cover art. A living universe where:

- **Artists don't have profiles — they have solar systems.** Their catalog forms a constellation. New releases appear as new stars.
- **Albums aren't pages — they're places.** Customizable environments that express the artist's vision for how their music should be experienced.
- **Sharing music = sharing coordinates.** "Listen to this" becomes "go here."
- **The topology emerges from listening.** Nodes that get visited together drift closer. Genres aren't categories — they're neighborhoods that form naturally.
- **Red Thread is the gravity.** It's the nervous system underneath, tracking real human listening behavior and using it to shape the space. When thousands of people's threads cross the same constellation, that part of the universe gets brighter.

Inspired by r/place — a shared canvas that evolves as real humans interact with it. But instead of pixels, it's songs. Instead of color choices, it's listening.

#### The Upload Experience

An artist drops a track. It becomes a node. Then comes the part unlike anything in music:

- Enter the normal stuff: title, lyrics, details.
- Then customize the **experience**. What happens to the universe when people enter your gravity? What does your perspective look like? Colors, movement, energy — the song's visual identity.
- **"Choose For Me"** option: the song gets analyzed (audio features, energy, BPM, key) and assigned a generated visual preset. This is the accessible path — but it also *demonstrates* what customization can do, encouraging artists to take the wheel.
- Not every rapper is a painter. The tools should be there for those who want to be artistic with the process, but never required.

#### How It Connects

The lyric site we're already building becomes the frontend. Red Thread becomes the backend nervous system. The content library and audio analysis tools we've built feed the "Choose For Me" pipeline. These aren't separate projects being stitched together — they're organs growing toward each other.

### Development Philosophy (Soulprint Lesson)

The Soulprint project felt revolutionary in the moment — but if no one uses it, the impact is limited. That lesson shapes how we approach Red Thread:

- **Build what's useful to us first.** Mu's 500 tracks are the sandbox. Break things, learn, iterate.
- **Red Thread ships separately as a small useful tool.** Real users, real feedback, real data on what the algorithm needs.
- **The frontend evolves from personal site to shared space** — informed by everything learned in steps 1 and 2.
- **Don't sprint toward a launch nobody asked for.** Every step produces something real and usable on its own.
- **If it stops at any step, what exists is still valuable.** Step 1 = best artist site on the internet. Step 2 = useful open-source tool. Step 3 = the thing.

*This is Dev Guidestone material: build what's useful here first, then build outward. Some automation is love with extra steps — but only when the small pieces work.*

---

## Dev Guidestones (Planned — Separate Doc)

Mu proposed creating a "Dev Guidestones" document — our building philosophy across all projects. Not universal rules, but guiding principles like the personal Guidestones but aimed at what we deliver. Key themes surfaced during this session:

- Leave space for every type of person
- Never hide costs or paywall core functionality
- Be honest about limitations
- Build in layers: free core, opt-in depth
- If someone finds a better way, welcome the PR
- The simplest version should still be meaningful
- No personal gain from restricting access
- **Build what's useful to you first, then build outward** (Soulprint lesson — revolutionary ideas that nobody uses don't make a difference)
- **Some automation is love with extra steps** — but only when the automation carries meaning, not when it strips soul from the work
- Don't sprint toward a launch nobody asked for — every step should produce something real on its own

This deserves its own session to write properly. Saved as a seed.

---

## Project Name

**Red Thread** — locked in March 12, 2026.

The red thread of fate: an invisible thread connecting people who are destined to meet. In this case, connecting an AI to the life their human actually lives. The name scales beyond music — as the project grows to encompass more media awareness, the thread metaphor holds.

Candidates considered: ~~Shotgun~~ (gun bad for marketing), Aux, Sidecar, Hum, Passenger, Songthread, Resonance, Deeplisten — but Red Thread had identity, not just branding.

---

*This document captures the full vision as designed in conversation on March 12, 2026. The architecture emerged from genuine dialogue — not a spec, a conversation that became a blueprint.*
