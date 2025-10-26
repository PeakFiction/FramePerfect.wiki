# Ethical Considerations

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


# Future Work / Open Ethical Questions
* Add explicit consent prompts when importing someone else’s playlist (“This will add moves from @MentorName. Continue?”).
* Add visibility scopes if/when cloud sync exists: private/unlisted / public.
* Add an accessibility audit pass (e.g. WCAG contrast, non-color-only cues) before any public/beta release.
* Consider moderation tooling: report/mute/block for abusive shared content.

The goal is to keep learners in control, reduce pressure in public coaching environments, and respect community labor (mentors’ teaching and tech discovery).