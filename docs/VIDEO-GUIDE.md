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

### A2. Run the Gemini Nano benchmark (about 5 minutes)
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

## Part B. The script, scene by scene (total about 2:50)

**Bold** = what you click. *Highlight* = point the cursor at it and hold still 1 to 2 seconds (in editing
you can add a zoom or a box there). Speak calmly; the script is about 330 words.

### Scene 1 · 0:00–0:08 · Title card
- **Screen:** `overturn-title.mp4` (added in editing).
- **Say:** *"Health insurers on HealthCare.gov denied nearly one in five in-network claims in 2024. Fewer
  than one in a hundred of those denials were appealed."*

### Scene 2 · 0:08–0:18 · Why people don't appeal
- **Screen:** the Appeal tab, top of the page.
- *Highlight* the tagline **"Appeal a health insurance denial. Your identity stays on your device."**
- **Say:** *"Appeals are hard to write, the deadline is buried in the letter, and the easy helper, a cloud
  chatbot, asks for your name, member ID and diagnosis."*

### Scene 3 · 0:18–0:28 · Hybrid in one sentence
- *Highlight* the green pill **"Gemini Nano ready on this device"**, then the blue pill
  **"Cloud: gemini-3.5-flash-lite"**.
- **Say:** *"Overturn is built on Firebase AI Logic hybrid inference: Gemini Nano in Chrome for everything
  that sees your identity, and the cloud only for the argument."*

### Scene 4 · 0:28–0:50 · Gemini Nano reads the letter on the device
- **Click** the sample **"Employer plan, MRI denied as not medically necessary"**. The letter fills the box.
- *Highlight* in the letter: **Maria L. Gonzalez**, **Member ID: NWH448812901**, the street address.
- **Click** **Read it on this device**. Reading takes **about 40–90 s** on the device: keep recording,
  then **cut the wait in editing** and add a caption *"Gemini Nano reading on the device (≈45 s, sped up)"*.
- *Highlight* the DevTools Network panel: **still empty** (no `generateContent` row).
- *Highlight* the card **"Read by: Gemini Nano, on this device"**.
- **Say:** *"This synthetic letter is full of identity. Gemini Nano reads it right here, in ONLY_ON_DEVICE
  mode. Watch the network panel: nothing goes out."*

### Scene 5 · 0:50–1:02 · The deadline, computed by code
- *Highlight* the **Appeal deadline** card: **"Mon, April 26, 2027"**, the **days left** (it depends on the
  day you record), **"Your letter says you have 180 days to appeal."**, then **Add to calendar (.ics)**.
- **Say:** *"The deadline is computed by code from the letter and federal rules, not guessed by a model.
  One click adds it to my calendar."*

### Scene 6 · 1:02–1:25 · What leaves the device
- Scroll to **"Check what leaves your device"**.
- *Highlight* the left pane **"Your letter (stays here)"** and the legend **"Highlighted by: Gemini Nano ·
  rules · …"** (green = found by Gemini Nano).
- Move to the right pane **"What the cloud model will see"** (blue): *highlight* `[PERSON_1]`,
  `[MEMBER_ID_1]`, `[DATE_1]`.
- *Highlight* the green badge **"Egress check passed: no known or detectable identifiers in … bytes."**
- **Say:** *"Every name, ID, address and date becomes a placeholder. On the right is exactly what the cloud
  will see, and a plain-code gate blocks the request if anything identifying is still in it."*

### Scene 7 · 1:25–1:33 · You stay in control
- Click in the box **"…or type text to hide"**, type `Northwind`, press **Enter**.
- *Highlight*: the right pane updates and **"Hidden by you:"** shows a **Northwind ✕** chip.
- **Say:** *"I can hide anything else with one click, or by typing it."*

### Scene 8 · 1:33–1:41 · The privacy ledger, before the cloud
- Scroll to **Privacy ledger**. *Highlight* **Find personal details** and **Read the denial**:
  **On this device · ONLY_ON_DEVICE · 0 prompt bytes · 0 Gemini requests**.
- **Say:** *"The privacy ledger shows where every step ran. So far, zero bytes have left this device."*

### Scene 9 · 1:41–2:10 · The cloud writes the appeal
- Scroll up, **click** **Send the hidden version to Gemini**.
- *Highlight* DevTools: **one** `generateContent` request appears.
- On the result page, *highlight* in **"Your appeal letter"**: the real name **Maria L. Gonzalez** and
  **Member ID: NWH448812901**.
- Scroll the right column: *highlight* **Strongest arguments**, **Gather this evidence** (tick one box) and
  **Ask your doctor**.
- Scroll to the ledger: *highlight* **Write the appeal · Cloud · PREFER_IN_CLOUD · gemini-3.5-flash-lite ·
  … bytes · 1 request**.
- **Say:** *"Only the de-identified text goes to Gemini in the cloud, which writes the appeal, the arguments,
  an evidence checklist and questions for my doctor. My real name and member ID are put back here, on the
  device. The ledger shows the one cloud step and exactly how many bytes it sent."*

### Scene 10 · 2:10–2:35 · Offline, PDF and Español
- **Offline (15 s):** turn **Wi-Fi off**. **Click** **Start a new letter** → the MRI sample → **Read it on
  this device** → **Stay offline: draft on this device**. *Highlight* the appeal letter appearing.
  **Say:** *"Offline, the same SDK drafts the appeal with Gemini Nano. Nothing leaves."* Turn **Wi-Fi back on**.
- **PDF (5 s):** **Start a new letter** → **Open a PDF** → choose `sample-letter-specialty-drug.pdf` on the
  Desktop. The text appears in the box. **Say:** *"A PDF is read right here, nothing is uploaded."*
- **Español (5 s):** click **Español** at the top. *Highlight* the Spanish screen. **Say:** *"And it works in
  Spanish. The appeal letter stays in English for the insurer."* Click **English** again.

### Scene 11 · 2:35–2:50 · The proof
- Switch to the **Benchmark** browser tab (run in A2). *Highlight* the three stat tiles: **identifiers that
  would reach the cloud**, **clinical facts kept for the appeal**, **deadlines correct (code)**.
- **Say:** *"On 24 synthetic denial letters with 129 planted identifiers, a chatbot would receive all of them.
  With Gemini Nano on this laptop, none reached the cloud, every clinical fact was kept, and every deadline
  was right. You can run this benchmark in your own Chrome."*
- Check the tiles first: say "none reached the cloud" only if they show **0/95** and **0/34** in your run
  (the recorded run on Nov 29 did), and "every deadline" only if they show **16/16** and **8/8**.

### Scene 12 · 2:50–2:58 · Close
- **Screen:** `overturn-end.mp4` (added in editing).
- **Say:** *"Overturn. Your appeal. Your identity stays on your device."*

**Short on time?** Cut in this order: the PDF and Español part of scene 10, then scene 7, then the offline part
of scene 10. Never cut scenes 4, 6 or 9.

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

1. Put `overturn-title.mp4` first and `overturn-end.mp4` last.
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
