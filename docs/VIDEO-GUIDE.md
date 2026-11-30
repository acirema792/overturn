# Overturn demo video: final recording guide

**Goal:** one video of about **2:50**, hard limit **3:00** (judges only watch the first 3 minutes). English
voice, English captions, **public on YouTube**, showing Overturn **working in Chrome on a computer with
Gemini Nano**.

**What judges must see, most important first:**
1. Gemini Nano reading the letter **on the device**, with the network panel staying quiet.
2. The side-by-side **"Check what leaves your device"** view and the green **egress check**.
3. Gemini **in the cloud** writing the appeal from de-identified text, with the real details coming back **on the device**.
4. The **privacy ledger**, the **offline** draft and the **benchmark** numbers.

**Never fake anything:** no simulated engine (`?engine=sim`), no edited-in results, no real personal data.
Every sample letter is synthetic.

**Links**
- Live app: https://acirema792.github.io/overturn/
- Benchmark tab (open it in a separate browser tab): https://acirema792.github.io/overturn/#/benchmark
- Code: https://github.com/acirema792/overturn

**Files in the video kit**: `overturn-title.mp4` (opening card), `overturn-end.mp4`
(closing card) and `sample-letter-specialty-drug.pdf` (a synthetic letter for the PDF scene).

---

## Part A. Set up the borrowed computer (about 45 minutes, once)

The computer needs to be **an Apple Silicon Mac (M1 or later)**, or a **Windows/Linux PC with a GPU with
more than 4 GB of video memory, or 16 GB of RAM**, plus about **22 GB of free disk** for the model.

### A1. Chrome with Gemini Nano (10 to 30 minutes, mostly waiting)
1. Install or update **Google Chrome**: open `chrome://settings/help` and wait for "Chrome is up to date".
   Relaunch if asked.
2. In the address bar, open `chrome://flags/#prompt-api-for-gemini-nano-multimodal-input`. Set it to
   **Enabled**, then click **Relaunch**. (This is only needed for photos; the rest works without it.)
3. Open **https://acirema792.github.io/overturn/**.
4. Check the pills at the top right:
   - **Green "Gemini Nano ready on this device"**: done, go to A2.
   - **Orange "Gemini Nano can be downloaded"**: click the sample **"Employer plan, MRI denied as not
     medically necessary"**, then **Download Gemini Nano (once), then read**. Wait (often 5 to 20 minutes)
     until the pill turns green. Then click **Start over**.
   - **"Gemini Nano not available in this browser"**: this computer isn't eligible. Open
     `chrome://on-device-internals` and take a screenshot of it.
5. Check the cloud too: there must be a blue **"Cloud: gemini-3.5-flash-lite"** pill and **no** orange
   **"Cloud blocked in this browser"** pill. (If you see "blocked": no VPN, no incognito, use a normal profile.)

### A2. Run the Gemini Nano benchmark (about 20 minutes; start it first)
1. Open a **new browser tab** (Ctrl+T on Windows, Cmd+T on Mac) and go to
   **https://acirema792.github.io/overturn/#/benchmark**.
2. Click **Run with Gemini Nano (on this device)**. Wait until both tables appear: about **20 minutes** (each letter takes 35–95 s on the device). Do A3 and A4 in the other tab meanwhile.
3. Click **Download results (JSON)**. Keep the file: its numbers go into BENCHMARK-RESULTS.md.
4. **Leave this tab open and don't click another menu in it:** the results disappear if you navigate away.
   You'll film it in scene 11.
5. Write down the Chrome version (`chrome://version`, first line) and the computer model.

### A3. Take the ledger screenshot (2 minutes; already done on Nov 29, skip it)
1. In the **first tab** (Appeal), click the MRI sample → **Read it on this device** → **Send the hidden
   version to Gemini**. Wait for **"Your appeal letter"**.
2. Scroll to **Privacy ledger**. It should show **Find personal details** and **Read the denial** as
   **On this device · ONLY_ON_DEVICE**, then **Write the appeal · Cloud · PREFER_IN_CLOUD**.
3. Take a screenshot of just the ledger: **Cmd+Shift+4** (Mac) or **Win+Shift+S** (Windows). Save it as
   `ledger-nano-and-cloud.png`.
4. Click **Start a new letter**.

### A4. Screen, tools and the network panel (10 minutes)
1. Close other apps and tabs (keep only the Appeal tab and the Benchmark tab). Turn on **Do Not Disturb**.
2. Maximise Chrome. Set the zoom to **110%** (Ctrl/Cmd and `+` once). Hide the bookmarks bar
   (Ctrl/Cmd+Shift+B).
3. Open **DevTools** in the Appeal tab: **F12** (Windows) or **Cmd+Option+I** (Mac).
   - Click the **Network** tab.
   - In the **Filter** box, type `generateContent`.
   - Tick **Preserve log**.
   - Dock DevTools at the **bottom** (⋮ menu in DevTools → **Dock side** → the bottom icon), about 20% of
     the screen height.
4. Copy `sample-letter-specialty-drug.pdf` from the kit to the **Desktop** (for scene 10).
5. **Recorder:**
   - **Mac:** Cmd+Shift+5 → **Record Entire Screen** → **Options** → Microphone: the built-in mic.
   - **Windows:** **Win+Alt+R** (Xbox Game Bar records the Chrome window), or Clipchamp → Record →
     Screen + Microphone.
   - 1080p if you can choose.
6. Keep this guide open on your phone or printed.

### A5. One full dry run, without recording (5 minutes)
Go through scenes 3 to 11 once without speaking. If the cloud answers within about 10 seconds, record right
away. Before recording: **Start a new letter**, and in DevTools click 🚫 (**Clear network log**).

---

## Part B. The script: "Can an AI fight your insurer without learning who you are?" (about 2:55)

**The format:** a challenge with three rounds, a running scoreboard and a final boss. It's fast, but every
claim is true and every number comes from the screen. **Energy:** talk like you're telling a friend
something wild, a little faster than normal, smiling. Short sentences. About 380 words.

**Legend:** **Bold** = what you click. *Highlight* = point the cursor and hold still 1 to 2 s.
🎬 = editing note (zoom, caption, sound). 🟩 = big on-screen text.

**The scoreboard (add in editing, top-right corner, from scene 3 to the end):**
`☁️ Bytes sent to the cloud: 0`. It stays **0** until scene 9, then changes to the real number from your
ledger (for example `2,708`) with a "ding". Never show a number the ledger doesn't show.

### Scene 1 · 0:00–0:06 · THE HOOK (no title card first!)
- **Screen:** the app with the MRI sample letter already in the box (click the sample **before** you start recording). 🎬 Fast zooms on **Maria L. Gonzalez**,
  **Member ID: NWH448812901** and the address, one per beat, each with a "whoosh".
- **Say:** *"This letter has a name, a member ID, an address and a diagnosis. I'm going to get an AI to fight
  the insurance company… without it ever learning who this is."*
- 🟩 `CHALLENGE: 0 identity sent to the cloud`

### Scene 2 · 0:06–0:16 · The stakes
- **Screen:** `overturn-title.mp4` (2 s), then the app home. 🟩 Big numbers popping in: `NEARLY 1 IN 5 CLAIMS DENIED`, then
  `FEWER THAN 1 IN 100 APPEALED`.
- **Say:** *"In 2024, HealthCare.gov insurers denied nearly one in five in-network claims. Fewer than one in a
  hundred got appealed. Why? Because the easy helper, a chatbot, wants everything: your name, your ID, your
  diagnosis."*

### Scene 3 · 0:16–0:26 · The rules of the challenge
- *Highlight* the green pill **"Gemini Nano ready on this device"**, then the blue **"Cloud: gemini-3.5-flash-lite"**,
  then the DevTools **Network** panel (filter `generateContent`).
- **Say:** *"So here are the rules. Gemini Nano, on THIS laptop, gets the real letter. The cloud gets nothing
  that identifies her. And the network panel stays open the whole time, so you can check me."*
- 🎬 Scoreboard appears: `☁️ Bytes sent to the cloud: 0`.

### Scene 4 · 0:26–0:46 · ROUND 1: Gemini Nano reads it, on the device
- 🟩 `ROUND 1`
- **Click** **Read it on this device**. Keep recording through the wait (about 55 s), then in editing **speed it
  up** with a visible `⏩ sped up · Gemini Nano reading on this laptop` label and a ticking clock.
- *Highlight* the Network panel: **still empty**. Then the card **"Read by: Gemini Nano, on this device"**.
- **Say:** *"Round one. Gemini Nano reads the whole letter, right here, in ONLY_ON_DEVICE mode. Requests to
  the cloud? Look… zero."*
- 🎬 A "ding" on the empty network panel.

### Scene 5 · 0:46–0:56 · Bonus: the deadline nobody can find
- *Highlight* the **Appeal deadline** card: **"Mon, April 26, 2027"**, the days left, then **Add to calendar (.ics)**.
- **Say:** *"Bonus: the deadline. Miss it and you lose, period. Code computes it from the letter and federal
  rules, no guessing, and one click puts it in my calendar."*

### Scene 6 · 0:56–1:18 · ROUND 2: what actually leaves
- 🟩 `ROUND 2`
- Scroll to **"Check what leaves your device"**. Split-screen feel: *highlight* the left pane **"Your letter
  (stays here)"**, then the right pane **"What the cloud model will see"**: `[PERSON_1]`, `[MEMBER_ID_1]`,
  `[DATE_1]`.
- *Highlight* the green badge **"Egress check passed: no known or detectable identifiers…"**.
- **Say:** *"Round two. Left: the real letter, and it never leaves. Right: exactly what the cloud will see.
  Maria is now PERSON one. And if anything identifying slips through, this gate slams the door. In plain
  code, not AI."*
- 🎬 Zoom punch on `[PERSON_1]`; a "door slam" sound on the badge.

### Scene 7 · 1:18–1:26 · "Don't trust me? Do it yourself."
- Click **"…or type text to hide"**, type `Northwind`, press **Enter**. *Highlight* the **Northwind ✕** chip.
- **Say:** *"Don't trust it? Hide anything yourself. Northwind: gone."*

### Scene 8 · 1:26–1:34 · Scoreboard check
- Scroll to **Privacy ledger**. *Highlight* **Find personal details** and **Read the denial**: **On this device ·
  0 bytes · 0 requests**.
- **Say:** *"Scoreboard check. Every step so far ran on this device. Zero bytes sent."*
- 🎬 Pulse the scoreboard `0`.

### Scene 9 · 1:34–2:02 · ROUND 3: the cloud's turn
- 🟩 `ROUND 3`
- **Click** **Send the hidden version to Gemini**. *Highlight* the Network panel: **exactly one**
  `generateContent` request.
- On the result, *highlight* **Maria L. Gonzalez** and **Member ID: NWH448812901** in **"Your appeal letter"**.
- Quick scroll: **Strongest arguments**, **Gather this evidence** (tick a box), **Ask your doctor**.
- *Highlight* the ledger row **Write the appeal · Cloud · … bytes · 1 request**.
- **Say:** *"Round three: the cloud. ONE request, with the de-identified text only. Gemini writes the appeal,
  the strongest arguments, an evidence checklist, even questions for my doctor. And her real name and ID? Put
  back right here, on the device. The cloud never saw them."*
- 🎬 Scoreboard flips to the real byte count from the ledger, with a "ding". 🟩 `1 request · 0 identity`.

### Scene 10 · 2:02–2:30 · Speed round
- 🟩 `SPEED ROUND` with a 3-2-1 countdown sound.
- **No internet (12 s):** Wi-Fi **off** → **Start a new letter** → sample → **Read it on this device** → **Stay
  offline: draft on this device** (speed up the wait, labelled). **Say:** *"No internet? Gemini Nano writes the
  appeal anyway."* Wi-Fi **on**.
- **PDF (6 s):** **Start a new letter** → **Open a PDF** → `sample-letter-specialty-drug.pdf`. **Say:** *"A PDF?
  Read on the device, never uploaded."*
- **Español (6 s):** click **Español**. **Say:** *"Spanish? ¡Claro que sí! The letter to the insurer stays in
  English."* Click **English**.

### Scene 11 · 2:30–2:48 · THE FINAL BOSS
- 🟩 `FINAL BOSS: 24 letters · 129 hidden identifiers`
- Switch to the **Benchmark** tab. *Highlight* the tiles one by one.
- **Say:** *"Final boss. Twenty-four denial letters with a hundred twenty-nine planted identifiers. Paste them
  into a chatbot and it gets all one hundred twenty-nine. Overturn with Gemini Nano?"* (pause one beat)
  *"Zero. Every clinical fact kept. Every deadline right."*
- 🎬 Drumroll before "Zero", then a big `0 / 129` with a "ding". **Say "zero" only if your tiles show 0/95 and
  0/34**, and "every deadline right" only with 16/16 and 8/8. Otherwise read the real numbers: it's still a win.
- Add in small text: `synthetic letters · run in Chrome on this laptop`.

### Scene 12 · 2:48–2:56 · The close
- **Screen:** `overturn-end.mp4`.
- **Say:** *"Overturn. The AI that argues your case and never learns who you are. Try it yourself, link below."*

**Short on time?** Cut in this order: the PDF and Español parts of scene 10, then scene 7, then the offline part
of scene 10. Never cut scenes 4, 6, 9 or 11.

**Keep it honest (judges notice):**
- The letters are synthetic: say "this letter", not "my letter".
- Always label sped-up waits.
- The scoreboard shows only numbers that are on screen.
- No sound effect or caption may claim something the app didn't show.

---

## Part C. If something goes wrong while recording

| What happens | What to do |
|---|---|
| The cloud step takes long, or "Google's free Gemini tier is busy. Trying again…" | Keep talking. If it takes more than about 20 s, stop, wait a minute, re-record scene 9 only. |
| "Here is a template letter instead" appears | That's the honest fallback. Re-record scene 9; don't publish a take that hides it. |
| The Nano pill isn't green | Redo A1. |
| "Cloud blocked in this browser" | Turn off the VPN, use a normal (not incognito) Chrome profile, reload. |
| The Benchmark tab lost its results | Click **Run with Gemini Nano (on this device)** again and wait. |
| You mis-click | Keep going and cut it in editing. |

## Part D. Editing (about 20 minutes: iMovie, CapCut or Clipchamp)

1. Start on the **hook** (scene 1), with no title card first. Put `overturn-title.mp4` 2 s into scene 2, and `overturn-end.mp4` last.
   Add the **scoreboard** overlay from scene 3, the 🟩 texts and light sound effects (whoosh, ding, drumroll): CapCut and Clipchamp have free ones.
   Cut every 2–4 s: no dead air.
2. Add **zoom-ins** (1.3 to 1.5×) on scenes 4 (network panel), 5 (deadline), 6 (right pane and badge) and 9
   (the one request and the restored name). Add a **box highlight** on the egress badge and the ledger rows.
3. Add **English captions** (auto-captions are fine; fix "Gemini Nano", "ONLY_ON_DEVICE", "Overturn",
   "Firebase AI Logic").
4. Trim pauses so the total is **under 3:00**. Export **1080p MP4**.
5. Never show: the Firebase console, any key or token, real personal data, the computer owner's files.

## Part E. Upload to YouTube (10 minutes)

1. https://studio.youtube.com → **Create** → **Upload videos** → choose the MP4.
2. **Title:** `Overturn: appeal a health insurance denial, your identity stays on your device (#BuildHybridAI)`
3. **Description:**
   ```
   Overturn helps patients appeal a health insurance denial without uploading their identity.
   Gemini Nano reads the letter on the device (Firebase AI Logic hybrid inference); only de-identified
   text goes to Gemini in the cloud, and the real details are put back on the device.

   Live app: https://acirema792.github.io/overturn/
   Code: https://github.com/acirema792/overturn
   Built for #BuildHybridAI 2026. All sample letters are synthetic. Not legal or medical advice.
   ```
4. **Audience:** "No, it's not made for kids". **Visibility: Public**. **Publish**.
5. Copy the link (`https://youtu.be/...`) for README.md and Devpost.
