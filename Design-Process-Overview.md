# 1. Project Snapshot


## Project name: FramePerfect
Domain: Helping intermediate Tekken 8 players turn knowledge (frame data, punishes, matchup notes) into repeatable execution they can trust in real matches. Our focus is on digital skill mastery in competitive fighting games.

Link: https://frame-perfect1.netlify.app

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


# 3. Audience
Intermediate Tekken players. They know the basics and can execute combos, but lack consistency, and can’t always apply what they “studied” during a real match. They usually practice solo and supplement with external guides

They care about:
* Efficiency
* Visible improvement
* Applying matchup knowledge under pressure.


# 4. Our Approach
Based on the weekly _**research**_ and _**stand-up**_(Appendix 2.0, 3.0). We have identified four design directions.
1.  Practice & Learning (Practice Planner / Smart Move Library / Guided Insights)
2.  Coaching & Communication (Live Coaching vs Async Review + shared clips). Coaching officially supports both “synchronous, rapid corrections” and “asynchronous, accurate documentation”.
3.  UI/architecture design prioritizing: Not disrupting player focus, Quickly resuming gameplay, Functionality available offline
4. Our ethics and fairness policy is founded on three core principles: ① Integrating ethics not merely as a slogan, but as functional elements and settings; ② Designing a UI that properly visualizes not only advanced users but also intermediate ones; ③ Continuously verifying for issues while operating within the actual community.


We frame improvement as a loop:
1. Record the exact input sequence and timing of (for example) a -12 punish or a wall combo.
2. Share that “drill file” with a learner, teammate, or student (Discord, local session, stream).
3. Replay & Reflect so timing can be drilled, then send attempts back for feedback.
This is intentionally social: it supports mentor ↔ mentee exchange and makes coaching portable across locals, streams, and voice calls. The unit requires that prototypes demonstrate multi-user social/mobile aspects, and our loop is explicitly collaborative.

### Theory & Limitations
We first explored a single service that allowed users to record their moves and instantly share them with the Library, but ran into database cost concerns.
We also considered live sharing of recorded sequences to multiple players at once, but fighting games are extremely CPU and memory-intensive, so opening the site during play would cause lag, and only one teammate even had a gaming PC to test it.
Because of cost, performance impact, and limited testability, we dropped this approach.


# 5. Solution Surfaces
## 5.1 OverlayHUD (teaching/stream layer)
* Displays combo / punish steps live during coaching or gameplay.
* Records and replays sequences with timing so that players can drill rhythm, not just button order.
* Let's mentors build structured “chapters/drills,” e.g., jab punishers → wall carry → wall ender.
* Enables quick sharing: “Here’s exactly what I just showed you on stream, go practice it.”
This is the “do it with me” layer.
<img width="780" height="501" alt="Screenshot 2025-10-26 at 6 42 52 PM" src="https://github.com/user-attachments/assets/91ce24c7-78cb-4294-88a6-2d3239d4b0e0" />
<img width="763" height="518" alt="Screenshot 2025-10-26 at 6 42 45 PM" src="https://github.com/user-attachments/assets/039b6ebb-07d6-4901-8325-59e6fa9aaee7" />



## 5.2 Move Library Website (reference + organization)
* Move Library (per character): fast search (“df2”, “electric”), filters by startup/advantage / CH launcher, and notes/favorites so players can mark “my reliable punishers.”
* Playlists: custom lists like “-12 punishers,” “wall enders,” “day 1 kit,” which can be reordered, renamed, and shared, with no accidental duplicates.
* Combo Maker: build combos by typing notation or tapping icons, preview as a clean visual strip, and export (e.g., for sharing or guides).
<img width="886" height="530" alt="Screenshot 2025-10-26 at 6 42 23 PM" src="https://github.com/user-attachments/assets/99e077af-0739-4062-b066-602f4d649cfa" />
<img width="901" height="517" alt="Screenshot 2025-10-26 at 6 42 31 PM" src="https://github.com/user-attachments/assets/28e3885e-feb2-4e1f-a141-bd3d60a96141" />
<img width="912" height="524" alt="Screenshot 2025-10-26 at 6 42 37 PM" src="https://github.com/user-attachments/assets/17dbdf3e-5897-4779-836d-88de2d4e95ca" />
<img width="596" height="319" alt="Screenshot 2025-10-26 at 6 50 15 PM" src="https://github.com/user-attachments/assets/0a358110-d54d-4bcf-8e8d-b28f4f9485d0" />

These features address two needs identified in the research: memorization (knowing the move set) and application (knowing when to use it).


# 6. Research Summary(Appendix 1.0)
We ran 6 interviews, 12 usability sessions (web + HUD), 2 live coaching observations, and a short survey (SUS 72.1). Players said playlists made lessons feel structured, the HUD reduced stress while teaching, and shared clips/playlists felt valuable, but alt-tabbing between browser and OBS broke flow, and they asked for mobile-first access and direct “send to HUD” syncing.


# 7. Prototype Status (Week 13)
<img width="491" height="332" alt="Screenshot 2025-10-26 at 6 43 44 PM" src="https://github.com/user-attachments/assets/25e8c68f-7483-4b19-aa93-4e8f25a89781" />
<img width="1414" height="2000" alt="2" src="https://github.com/user-attachments/assets/f45329ed-c0fe-46a6-8ff1-c3575e02c5dd" />
<img width="1414" height="2000" alt="3" src="https://github.com/user-attachments/assets/51ae4c2c-15b7-47d0-96e5-c3773f293c1b" />



# 8. Future Work / Open Ethical Questions
* Add explicit consent prompts when importing someone else’s playlist (“This will add moves from @MentorName. Continue?”).
* Add visibility scopes if/when cloud sync exists: private/unlisted / public.
* Add an accessibility audit pass (e.g., WCAG contrast, non-color-only cues) before any public/beta release.
* Consider moderation tooling: report/mute/block for abusive shared content.

The goal is to keep learners in control, reduce pressure in public coaching environments, and respect community labor (mentors’ teaching and tech discovery).



### Contributions
Muhammad Sakhran Thayyib (testing, Final system adjustments for OverlayHUD and Move Library Website)

Jou Wakabayashi(implementing the OverlayHUD system and design)

Ardhika Satria Narendra (implementing the Move Library Website)

# References

* Clark, H. H., & Brennan, S. E. (1991). Grounding in communication. In L. B. Resnick, J. M. Levine, & S. D. Teasley (Eds.), Perspectives on socially shared cognition (pp. 127–149). American Psychological Association.
* Aoki, P. M., Grinter, R. E., Hurst, A., Szymanski, M. H., Thornton, J. D., & Woodruff, A. (2002). Sotto Voce: Exploring the interplay of conversation and mobile audio spaces. In Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (pp. 431–438). ACM.
* Satyanarayanan, M. (2011). Mobile computing: The next decade. Proceedings of the 1st ACM Workshop on Mobile Cloud Computing & Services: Social Networks and Beyond, 5–10.
* (Used here for principles of resumability, offline-first, and attention as a scarce resource.)
* Grudin, J. (1994). Groupware and social dynamics: Eight challenges for developers. Communications of the ACM, 37(1), 92–105.
* Loke, L., & Matthews, B. (2020). Ethics for interaction design. [Course reading / teaching reference on embedding ethics as practice, not appendices.]
* (If this is a course chapter / lecture note rather than a published book chapter, you can cite it as instructional material:
* Loke, L., & Matthews, B. (2020). Ethics for interaction design [Lecture notes]. School of Information Environments.)
* Winner, L. (1980). Do artifacts have politics? Daedalus, 109(1), 121–136.
* Akrich, M. (1992). The de-scription of technical objects. In W. E. Bijker & J. Law (Eds.), Shaping technology / building society: Studies in sociotechnical change (pp. 205–224). MIT Press.
* Bernstein, M. S., Little, G., Miller, R. C., Hartmann, B., Ackerman, M. S., Karger, D. R., Crowell, D., & Panovich, K. (2011). Soylent: A word processor with a crowd inside. In Proceedings of the 24th annual ACM symposium on User interface software and technology (pp. 313–322). ACM.

# Appendices

## appendix1.0
### Purpose
We ran research to confirm two core assumptions behind FramePerfect:
Intermediate players don’t just need information (frame data, combo lists), they need structured, confidence-building repetition with timing that they can reuse in real match flow.
Coaching in this scene is already social (Discord calls, Twitch, locals), so our tool has to travel with that coaching instead of replacing it. It needs to “slot in” to existing behavior, not force a new platform.

### Methods
6 semi-structured interviews (3 mentors/streamers/club leads, 3 learners; 30–45 min each)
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

## appendix2.0
<img width="358" height="679" alt="Screenshot 2025-10-26 at 9 22 53 PM" src="https://github.com/user-attachments/assets/fbfe6461-4194-40a7-a00f-617c505dced0" />
<img width="546" height="531" alt="Screenshot 2025-10-26 at 9 22 03 PM" src="https://github.com/user-attachments/assets/5683a2c5-fca1-4602-a246-81fa231d6e74" />
<img width="572" height="513" alt="Screenshot 2025-10-26 at 9 21 21 PM" src="https://github.com/user-attachments/assets/e9b48c4c-da42-4d91-9392-9aa4a788f681" />
<img width="505" height="670" alt="Screenshot 2025-10-26 at 9 20 33 PM" src="https://github.com/user-attachments/assets/dc3a8da8-3ae1-43e1-8ac3-392a6262a2d2" />
<img width="505" height="513" alt="Screenshot 2025-10-26 at 9 19 49 PM" src="https://github.com/user-attachments/assets/9a6c003b-2752-42bb-af7e-0199af769fee" />
<img width="525" height="501" alt="Screenshot 2025-10-26 at 9 18 54 PM" src="https://github.com/user-attachments/assets/01c7779d-5648-476e-986d-8e60d780463b" />
<img width="535" height="688" alt="Screenshot 2025-10-26 at 9 18 12 PM" src="https://github.com/user-attachments/assets/27240d75-8ff4-4860-9995-b5bd7fee821c" />

## appendix3.0
Stand-up Log (Week 5 presentation after feedback)
Attendees: Jou / Muhammad / Ardhika
Context: First stand-up after Week 5 presentation + professor’s feedback on project direction
Professor’s key feedback (summary):
1. “This should not be just a reference database. It has to be a tool that is actually useful in a real coaching/teaching situation.”
2. “Reference alone is weak. You need to design how players actually internalize and repeat timing under match pressure.”
3. “You’re allowed to narrow. Focus on intermediate players, not everyone. Solve their pain.”
4. “Ethics, consent, credit, and power dynamics are not an appendix. They are product requirements.”
Stand-up Outcomes (what we agreed to change):
* We are officially scoping the target user to intermediate Tekken players. Beginners are out of scope for now.
* The product is now defined as two connected surfaces, not just a library:
> OverlayHUD = the “live coaching / streaming / in-match” layer
> Move Library / Playlists = the “organize, review, take-home homework” layer
* We’re locking in the core loop “Record → Share → Replay” as the value: a coach records timing, shares it, learner practices that exact rhythm.
* Ethical requirements (consent prompts, visibility scope, non-shaming copy, keeping author credit on shared drills) are now part of MVP scope, not a later add-on.
* Our success metric shifts from “did you memorize the data?” to “can you reliably execute the correct punish/sequence under pressure, and do you feel confident doing it?”
Action Items (per person):
* Jou:
> * Prototype the OverlayHUD flow where the coach can surface “do this, then this, then this” live, so they don’t have to repeat the same instructions 20 times on stream verbally.
> * Draft an ethics/tone checklist for HUD text to ensure we never shame the learner on screen.
* Muhammad:
> * Reposition the Move Library from “a list of moves” to “exportable homework packs,” e.g. “-12 punishers,” “wall carry into wall ender,” “Day 1 kit,” that you can DM to someone.
> * Produce first-pass web layout so a player can quickly check punish options on their PC while sitting at locals.
* Ardhika:
> * Start a lightweight prototype for exporting a drill (timed input sequence) from HUD as a local file, and letting another player import/replay it.
> * Spec the consent dialog: “You’re about to import @CoachName’s drill. Continue?” including author credit and scope of visibility.

* Blockers/risks (shared):
* Performance: Some setups lose FPS if the browser is open during live matches. So for now we’re prioritizing a lightweight HUD overlay and postponing heavy real-time sync / multi-recipient streaming.
* Measurement: We still need a practical way to evaluate “repeatability under pressure.” Short term we’ll use:
Does the learner report more confidence?
Does the coach have to re-explain the same sequence less often?