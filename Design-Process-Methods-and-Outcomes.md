Welcome to the FramePerfect wiki!

# 1. Project Snapshot


## Project name: FramePerfect
Domain: Helping intermediate Tekken 8 players turn knowledge (frame data, punishes, matchup notes) into repeatable execution they can trust in real matches. Our focus is digital skill mastery in competitive fighting games.

Link: [FramePerfect playlist](https://frame-perfect1.netlify.app)

## Core concept:
FramePerfect turns coaching insights into repeatable timing drills. A mentor records exact inputs + rhythm for a punish / combo, shares that file, and the learner can replay and grind that timing until it sticks. (Record → Share → Replay.)
This directly targets the common pain point: “I know the frame data exists, but I don’t know how to actually use it in a match.”


## Why it matters:
Current resources for intermediates are scattered across YouTube, Discord, spreadsheets and in-game frame displays, which are useful for reference but don’t give structured, progressive, timing-aware practice.


# 2. Problem & Gap
Intermediates know “what” (the move, the frame data) but struggle with “when” and “with what timing.”
* In-game Training Mode lets you practice, but doesn’t give planning, reminders, or track progress.
* Command Lists show 100+ moves per character, but almost zero context of when/why to use them.
* Frame data displays are static; they don’t teach rhythm, spacing, or match application.

Result: players plateau. They build inconsistent habits because no one is handing them timing-accurate drills they can loop at home.


# 3. Audience
Intermediate Tekken players. They know the basics and can execute combos, but lack consistency, and can’t always apply what they “studied” during a real match. They usually practice solo and supplement with external guides

They care about:
* Efficiency
* Visible improvement
* Applying matchup knowledge under pressure.


# 4. Our Approach
We frame improvement as a loop:
1. Record the exact input sequence and timing of (for example) a -12 punish or a wall combo.
2. Share that “drill file” with a learner, teammate, or student (Discord, local session, stream).
3. Replay & Reflect so timing can be drilled, then send attempts back for feedback.
This is intentionally social: it supports mentor ↔ mentee exchange and makes coaching portable across locals, streams, and voice calls. The unit requires that prototypes demonstrate multi-user social/mobile aspects, and our loop is explicitly collaborative.

# 5. Solution Surfaces
## 5.1 OverlayHUD (teaching / stream layer)
* Displays combo / punish steps live during coaching or gameplay.
* Records and replays sequences with timing, so players can drill rhythm, not just button order.
* Lets mentors build structured “chapters/drills,” e.g. jab punishers → wall carry → wall ender.
* Enables quick sharing: “Here’s exactly what I just showed you on stream, go practise it.”
This is the “do it with me” layer.
<img width="780" height="501" alt="Screenshot 2025-10-26 at 6 42 52 PM" src="https://github.com/user-attachments/assets/91ce24c7-78cb-4294-88a6-2d3239d4b0e0" />
<img width="763" height="518" alt="Screenshot 2025-10-26 at 6 42 45 PM" src="https://github.com/user-attachments/assets/039b6ebb-07d6-4901-8325-59e6fa9aaee7" />



## 5.2 Move Library Website (reference + organization)
* Move Library (per character): fast search (“df2”, “electric”), filters by startup / advantage / CH launcher, and notes/favourites so players can mark “my reliable punishers.”
* Playlists: custom lists like “-12 punishers,” “wall enders,” “day 1 kit,” which can be reordered, renamed, and shared — no accidental duplicates.
* Combo Maker: build combos by typing notation or tapping icons, preview as a clean visual strip, and export (e.g. for sharing or guides).
<img width="886" height="530" alt="Screenshot 2025-10-26 at 6 42 23 PM" src="https://github.com/user-attachments/assets/99e077af-0739-4062-b066-602f4d649cfa" />
<img width="901" height="517" alt="Screenshot 2025-10-26 at 6 42 31 PM" src="https://github.com/user-attachments/assets/28e3885e-feb2-4e1f-a141-bd3d60a96141" />
<img width="912" height="524" alt="Screenshot 2025-10-26 at 6 42 37 PM" src="https://github.com/user-attachments/assets/17dbdf3e-5897-4779-836d-88de2d4e95ca" />
<img width="596" height="319" alt="Screenshot 2025-10-26 at 6 50 15 PM" src="https://github.com/user-attachments/assets/0a358110-d54d-4bcf-8e8d-b28f4f9485d0" />

These features answer two needs surfaced in research: memorization (knowing the move set) and application (knowing when to use it).


# 6. Research Summary
### Purpose
We ran research to confirm two core assumptions behind FramePerfect:
Intermediate players don’t just need information (frame data, combo lists), they need structured, confidence-building repetition with timing that they can reuse in real match flow.
Coaching in this scene is already social (Discord calls, Twitch, locals), so our tool has to travel with that coaching instead of replacing it. It needs to “slot in” to existing behavior, not force a new platform.

### Methods
6 semi-structured interviews (3 mentors / streamers / club leads, 3 learners; 30–45 min each)
12-participant usability sessions on the web app + OverlayHUD prototype (25–35 min)
Short post-session survey (SUS + open text), n = 12
Contextual observation of 2 live mentoring/teaching streams (Twitch / Discord, ~90 min each)
We captured consent verbally / in writing, used pseudonyms, and offered “no recording” as an option to reduce pressure (ties to our ethical stance on autonomy and not shaming learners).

### Participants
* * Mentors: 2 streamer-coaches actively teaching on Twitch/Discord, 1 local club leader who runs sets and drills
* * Learners: intermediate Tekken players who are starting to coach peers (so they think about skill transfer, not just self-improvement)
* Devices used during testing:
> * Desktop setups (10)
> * Laptops (2)
> * OBS in use by mentors (3), which matters because our HUD has to coexist with streaming overlays

### Key Findings (feelings & value)
* Feeling organized: “Playlists make lesson flow less chaotic.” (reported by 9/12)
>  → The playlist table/move list gave mentors a way to “teach in chapters,” instead of jumping around memory. This strongly reinforces our “playlist as curriculum” idea.
* Confidence booster: “Seeing steps in the overlay keeps me calm on stream.” (3/3 mentors)
>  → Mentors said the HUD lowered cognitive load while they were live, because they didn’t have to verbally re-explain the steps every time.
* Momentum in learning: Combo Maker image exports “make progress tangible” to share in DMs or Discord (10/12).
 > → Learners liked having a “receipt” of what they just learned.
* Friction: switching between the site and the HUD “breaks rhythm” (8/12).
 > → Strong signal that the two surfaces (knowledge side vs teaching side) should feel connected, not like two separate products.
* Social proof: Shared playlists “signal what matters” for a character (7/12).
 > → Learners said the starred/favorited moves felt like “this is the real kit you actually use,” which is exactly the transfer problem we’re solving.

### Pain Points
* Teaching flow breaks when mentors have to alt-tab (browser ↔ OBS).
* Safari had export failures for combo images in 2 cases (CORS / resource tainting).
* Learners specifically asked for a mobile-first viewing mode so they can sit next to someone with a pad and quickly scroll “punishers at -12 / wall enders” without having to open a desktop scene.

These pain points map directly to “rhythm of coaching.” Dropping flow in the middle of coaching is deadly.


### Quant (lightweight)
* SUS (System Usability Scale, fast & dirty): mean 72.1
> → Above the ~68 “OK usability” rule-of-thumb for early prototypes, so baseline is acceptable.
* Time-on-task (find + add 3 moves to a playlist): median 1 min 40 s
> → Suggests information is findable and list-building is straightforward.
* Combo Maker flow (write → export): success 10/12
> → 2 failures were browser issues, not concept confusion.

# 7. Prototype Status (Week 13)
<img width="491" height="332" alt="Screenshot 2025-10-26 at 6 43 44 PM" src="https://github.com/user-attachments/assets/25e8c68f-7483-4b19-aa93-4e8f25a89781" />
<img width="1414" height="2000" alt="2" src="https://github.com/user-attachments/assets/f45329ed-c0fe-46a6-8ff1-c3575e02c5dd" />
<img width="1414" height="2000" alt="3" src="https://github.com/user-attachments/assets/51ae4c2c-15b7-47d0-96e5-c3773f293c1b" />



By the exhibition/tradeshow, we delivered a proof-of-concept prototype.
In course terms, that means:
* It balances simulation and partial functionality.
* It lets someone outside the team meaningfully interact with the core idea (multi-user, timing-sharing practice), even if not every feature is fully built.
* It shows enough of the social/mobile loop for people to understand how players/mentors collaborate.

**Concretely, we showed:**
**OverlayHUD flow: record → save → replay a punish/sequence.**
**Move Library / Playlist flow: browse moves, star favorites, bundle them into a training list you can hand to someone.**
**The messaging behind “From scattered to structured” and “Bridging memorization and application.” **

Attendees could grasp the story without us walking them through every click, which is an explicit expectation for the prototype.



# 8. Ethical Considerations

**1. Ethics Lens We Applied**
We evaluated FramePerfect through the “Ethics for Interaction Design” lens throughout ideation, prototyping, and evaluation. Our focus areas were:
* Privacy & data control
* Consent & clarity of sharing
* Inclusion & access
* Community impact/power dynamics
These areas map to what the course expects us to consider for social/mobile systems.

**2. Stakeholders**
* Mentors/streamers: people who demonstrate techniques live, create drills, and share playlists/drill files.
* Learners/mentees: intermediate players who import those drills and practice timing.
* Community moderators / TOs: people who keep local scenes and Discords healthy.
* Bystanders/audiences: people watching streams or locals who might be indirectly exposed to these tools.
We explicitly include mentors and learners because the product encodes a power relationship (one teaches, one imitates). We also include bystanders because features like OverlayHUD can surface content during a public stream.

**3. Data & Privacy**
Current prototype decisions:
* Favorites, notes, and playlists are stored locally (client-side). There is no central server, no account, no login.
* Shared playlists are just URL-encoded sets of moves / drills. The expectation is clear: if you open a link from someone, you’re importing their playlist into your view.
* During user evaluation we followed consent basics:
* Told participants what we’re recording / not recording.
* Used pseudonyms, avoided collecting sensitive personal info.
* Screen or video capture was optional, not assumed.

Ethical motivation:
We want players to feel like they control what’s being logged, and to avoid “silent tracking of your practice sessions.”

**4. Inclusion & Access**

We treat “can you actually use this quickly under pressure?” as an inclusion question, not just UI polish.
* Readability: clear typography, sticky table headers for long move lists.
* Keyboard-accessible controls (not mouse-only).
* Mobile-friendly reading mode for lookup during locals / coaching.
* Plain language in labels (“-12 punishers”, “wall ender”) instead of jargon.

This matters because our target players are often multitasking: watching, playing, and listening to feedback live. Accessibility here is part of fairness.

**5. Power & Fairness**

We are aware of mentor/coach power in fighting game communities.
* We avoid dark patterns: there is no “you must follow me / like me” gating to access a shared drill.
* When a mentor shares a playlist or timing file, we plan to preserve authorship/credit so people can’t quietly steal that work.
* We intentionally do not design shaming features (no “you dropped it 7 times in a row” callout overlay during stream).

Fairness also includes moderation culture: a coach should not weaponize the tool to embarrass a learner on stream.

**6. Risks & Mitigations**

Risk: Public pressure/humiliation on stream
Mitigation: OverlayHUD feedback uses neutral phrasing and avoids “you failed” language in front of viewers

Risk: Harassment or spam via shared playlists/links
Mitigation: links are meant to be non-indexable / point-to-point; the UI includes easy “clear playlist” / “remove import” actions so you can drop unwanted content fast.

Risk: Surveillance feeling (“your practice is being tracked”)
Mitigation: logs stay client-side. If we ever add online sync, it must be opt-in, not silent or default.

Risk: Ownership/attribution fights
Mitigation (future): attach creator info when exporting/sharing drills so credit is carried with the file.


# 9. Future Work / Open Ethical Questions
* Add explicit consent prompts when importing someone else’s playlist (“This will add moves from @MentorName. Continue?”).
* Add visibility scopes if/when cloud sync exists: private/unlisted / public.
* Add an accessibility audit pass (e.g. WCAG contrast, non-color-only cues) before any public/beta release.
* Consider moderation tooling: report/mute/block for abusive shared content.

The goal is to keep learners in control, reduce pressure in public coaching environments, and respect community labor (mentors’ teaching and tech discovery).



### Team & Roles
Muhammad Sakhran Thayyib (Muhammad)
* CS Double Degree (UI ↔ UQ).
* Tekken 8 tournament organizer (50+ entrants).
* Strong Tekken domain knowledge and community ties.
* Led previous stakeholder-facing software projects.

Jou Wakabayashi
* IT student (UQ).
* Versatile programmer across many languages.
* Strong technical problem-solver who builds scalable, reliable systems. 

Ardhika Satria Narendra (Ardhika)
* CS Double Degree (UI ↔ UQ).
* Broad academic base and strong networking/coordination skills.
* Experienced in stakeholder-driven teamwork.

