# LabelSpeak Development Guide

## 0) Non-negotiable constraints (must pass)

These are “fail the challenge” items if broken:

1. **Submission format:** App Playground `.swiftpm` inside a **ZIP**. ([Apple Developer][1])
2. **Offline:** Must not rely on any network connection; all resources must be bundled locally. Judges run it offline. ([Apple Developer][1])
3. **ZIP size:** **≤ 25 MB** total. ([Apple Developer][1])
4. **Timebox:** The core experience must be fully understandable + completable in **≤ 3 minutes**. ([Apple Developer][1])
5. **Toolchain:** Must run on **Swift Playgrounds 4.6** or **Xcode 26+**. ([Apple Developer][1])
6. **English content only**. ([Apple Developer][1])
7. **Written responses matter:** Apple judges the **content of written responses** (not just the app). ([Apple Developer][1])
8. **No judge tracking / analytics / forced sign-in** (risk of disqualification). ([Apple Developer][1])

---

## 1) What “success” means for Swift Student Challenge

### Official selection lens (what you’re trying to demonstrate)

Winners are selected based on excellence in **innovation, creativity, social impact, or inclusivity**. ([Apple Developer][2])

### Official judging rubric (what gets scored)

Apple judges submissions on:

* **Technical accomplishment** in the playground
* **Creativity of ideas** in the playground
* **Content of written responses** ([Apple Developer][1])

**LabelSpeak’s thesis:** It’s an *inclusive*, *blind-first* grocery companion that makes food labels usable in real life by extracting key safety info (allergens + nutrition facts) and delivering it in a fast, audio-led workflow.

---

## 2) Product definition

### One-sentence pitch

**LabelSpeak** lets blind/low-vision shoppers point the camera at a food label and instantly hear **allergen warnings** and **nutrition facts** (e.g., “sodium,” “carbs,” “protein”), offline.

### Primary user

* Blind / low-vision individual shopping independently.

### Secondary users

* Caregivers shopping for someone with allergies.
* Anyone who needs quick allergen confirmation.

### Core user problem (concrete)

Food packaging is text-dense and inconsistent. Blind shoppers can’t reliably read ingredient panels or find allergen statements quickly, especially under time pressure.

---

## 3) Minimum viable scope (what must ship)

LabelSpeak should be built around **one flawless flow** that a judge can complete in < 3 minutes.

### MVP Feature Set (required)

A) **Scan label (camera)**

* User opens app → taps “Scan Label” → camera view appears.
* App captures a still frame (or uses live scanning if supported) and runs on-device OCR.
* Must work offline. ([Apple Developer][1])

B) **Allergen detection + spoken output**

* App identifies and announces:

  1. explicit “Contains: …” statements
  2. “May contain …” / cross-contamination language
  3. allergens mentioned inside the ingredients list (e.g., “whey (milk)”).
* Speech output uses system TTS (AVSpeechSynthesizer). ([Apple Developer][3])

C) **Nutrition query (tap-first, voice optional)**

* After scanning, user can ask: “Carbs / Sodium / Protein” and app speaks the amount per serving.
* **Critical:** Provide large, accessible **buttons** for each nutrient so the feature works even if speech recognition isn’t available offline.

D) **Accessibility-first UI**

* VoiceOver navigable (labels, hints, focus order). ([Apple Developer][4])

E) **Offline demo labels**

* Bundle **3–5 sample product label images** locally so judges can complete the experience even if camera scanning is imperfect.

---

## 4) Stretch goals (only if MVP is rock-solid)

These can elevate “wow” without increasing risk:

1. **Voice command layer** (“sodium”, “carbs”, “protein”)

* Use `SFSpeechRecognizer` only as a convenience layer, never required.
* Speech recognition may require internet for some locales; check availability and gracefully fallback. ([Apple Developer][5])

2. **Confidence + clarification dialogue**

* If OCR confidence is low, app says: “I’m not sure—try closer / better lighting / focus on Nutrition Facts.”

3. **Haptic + audio earcons**

* Short tones/haptics for “scan succeeded,” “allergen found,” “nutrition found.”

4. **Avoid list (local only)**

* Simple local storage of allergens to watch for (e.g., peanuts, milk).
* After scan, app announces: “Matches your avoid list: milk.”

---

## 5) Experience design: the 3-minute “judge script”

Your app should feel like a guided experience with a beginning, middle, end.

### 0:00–0:15 — Instant context

* Spoken + on-screen:
  “LabelSpeak helps blind and low-vision shoppers hear allergens and nutrition facts from labels—offline.”

### 0:15–1:15 — Scan

* Tap “Scan Label”
* Point camera at label OR pick “Try a Demo Label” (bundled images)
* App processes and says:
  “I found allergens. Possible allergens: Milk, Soy. Warning: May contain peanuts.”

### 1:15–2:20 — Nutrition facts query

* Screen shows big buttons: Calories, Carbs, Sodium, Protein
* User taps “Sodium” (or says it)
* App says: “Sodium: 410 milligrams per serving.”

### 2:20–3:00 — Completion moment

* App offers “Save summary” (optional) and ends with:
  “Scan another label or choose a different demo.”

**Success criteria:** A judge can do the entire flow without guessing, without network, and without reading paragraphs.

---

## 6) Technical approach (implementation requirements)

### 6.1 OCR (on-device, offline)

Use Apple Vision text recognition (`VNRecognizeTextRequest`) to extract text from the captured image. ([Apple Developer][6])

**Implementation requirements:**

* Preprocess image for readability (crop to ROI, increase contrast if needed).
* Recognize text at high accuracy (set recognition level appropriately).
* Return both:

  1. raw recognized strings
  2. structured blocks/lines for Nutrition Facts parsing.

### 6.2 Nutrition facts extraction (rule-based parser)

Build a deterministic parser (no network, no big model) to locate:

* “Nutrition Facts” region
* common nutrient keys: calories, total fat, sodium, total carbohydrate, protein, sugars, fiber
* numeric values + units (“g”, “mg”, “%”).

**Parser requirements:**

* Handle variations: “Total Carbohydrate” vs “Carbohydrates” vs “Carb.”
* Prefer per-serving values (announce serving size if found).
* If multiple matches found, choose nearest to “Nutrition Facts” header.

### 6.3 Allergen extraction (hybrid rules)

Use a 2-pass method:

1. **Explicit statements (highest priority)**

   * “CONTAINS:”
   * “MAY CONTAIN:”
   * “PRODUCED IN A FACILITY…”
2. **Ingredient scanning (fallback)**

   * Scan ingredients for common allergens and synonyms.

**Allergen list (MVP):**

* Milk, Egg, Fish, Shellfish, Tree nuts, Peanuts, Wheat, Soy, Sesame (+ common synonyms like whey/casein for milk).

**Output policy:**

* Always distinguish:

  * “Contains X” vs “May contain X”
* Speak warnings first.

### 6.4 Text-to-speech

Use `AVSpeechSynthesizer` for spoken output. ([Apple Developer][3])
Design speech to **complement** VoiceOver, not fight it (avoid talking over VoiceOver focus). Apple explicitly discusses integrating speech synthesis thoughtfully with assistive tech. ([Apple Developer][7])

**Speech requirements:**

* Short phrases; never long monologues.
* Provide “Repeat” and “Stop” controls.

### 6.5 Speech recognition (stretch, optional)

If implemented:

* Must check `SFSpeechRecognizer.isAvailable` / locale support and display/tell user if voice input isn’t available. ([Apple Developer][5])
* Assume offline may fail; always keep tap fallback.
* This is essential because speech recognition can require internet depending on locale/device conditions. ([Apple Developer][8])

### 6.6 Permissions & capabilities (Playgrounds)

In Swift Playgrounds, you add permission purpose strings/capabilities via **App Settings → Capabilities**. ([Apple Developer][9])
Required capabilities:

* Camera (MVP)
* Speech Recognition (only if you implement speech input)

---

## 7) Accessibility requirements (must meet)

Treat these as acceptance tests, not “nice to have.”

### VoiceOver & labeling

* Every control has a concise label (e.g., “Scan label,” “Sodium button”). ([Apple Developer][10])
* Logical reading order; avoid unlabeled icons. ([Apple Developer][10])
* Provide hints where needed (“Double tap to start scanning.”)

### Accessible interaction model

* Large tap targets
* Avoid gestures that require precision
* Provide redundant modalities: audio + tactile cue + on-screen text summary.

### Audio behavior

* Respect the user: allow pause/stop; don’t trap them in speech.
* Avoid overlapping speech with VoiceOver focus announcements (coordinate timing).

---

## 8) Offline + performance engineering

### Offline checklist

* No remote fonts, no remote images, no API calls, no telemetry. ([Apple Developer][1])
* Demo labels are bundled locally.
* If speech recognition isn’t available, app remains fully functional (tap-first).

### Performance targets

* OCR processing time: **< 2 seconds** on typical device if possible.
* UI remains responsive during OCR (show “Listening/Scanning…” and allow cancel).

---

## 9) Size budgeting (ZIP ≤ 25 MB)

### Budget strategy

* Code: tiny
* Main size drivers: **images, audio, bundled assets**

**Hard rules:**

* Limit demo labels to **3–5 images**, compressed.
* Avoid bundling long audio tracks. Use TTS instead.
* Avoid bundling any ML models.

---

## 10) Quality gates (definition of done)

### Functional acceptance tests (must pass)

1. Launch app with airplane mode: everything still works. ([Apple Developer][1])
2. Demo label scan yields at least one allergen and one nutrient successfully.
3. “Sodium” button speaks the correct value and unit.
4. All controls are reachable with VoiceOver; no unlabeled buttons. ([Apple Developer][10])
5. ZIP exported is under 25 MB. ([Apple Developer][1])

### Reliability tests (strongly recommended)

* Test 10+ scans under different lighting.
* Test at least one low-quality label and ensure the “not confident” fallback messaging works.

---

## 11) Written submission responses (must be engineered, not improvised)

Because Apple judges written responses directly, plan them like part of the product. ([Apple Developer][1])

**Your written narrative must explicitly connect:**

* the real problem (blind/low-vision independence, food safety),
* why offline matters (shopping environments, privacy),
* what is technically accomplished (Vision OCR, robust parsing, accessibility),
* what makes it creative/innovative (fast audio-first UX, clear “contains vs may contain” reasoning).

---

## 12) “Distinguished Winner” upgrade checklist (if time permits)

To push from “good” to “exceptional,” aim for:

* a delightful, *error-tolerant* audio experience,
* smart parsing edge cases,
* documented user feedback (even 1–2 interviews),
* strong written story that clearly expresses inclusivity impact and design thinking.

---

## 13) Recommended build order (to avoid scope traps)

1. **Offline demo mode** (bundled labels) → OCR → parse → speak (most judge-proof)
2. Add **live camera capture**
3. Add **allergen confidence + “contains vs may contain”**
4. Add **nutrition query buttons**
5. Add **VoiceOver polish**
6. Only then consider **voice commands** (optional layer)

---

If you want, I can turn this into a **one-page checklist** you can print and use as your “release criteria,” plus a **3-minute judge walkthrough script** (exact lines the app should speak) so the experience feels intentional and polished.

[1]: https://developer.apple.com/swift-student-challenge/policy/?utm_source=chatgpt.com "Swift Student Challenge 2026 Terms and Conditions"
[2]: https://developer.apple.com/swift-student-challenge/?utm_source=chatgpt.com "Swift Student Challenge"
[3]: https://developer.apple.com/documentation/avfaudio/avspeechsynthesizer?utm_source=chatgpt.com "AVSpeechSynthesizer | Apple Developer Documentation"
[4]: https://developer.apple.com/documentation/uikit/supporting-voiceover-in-your-app?utm_source=chatgpt.com "Supporting VoiceOver in your app"
[5]: https://developer.apple.com/documentation/speech/sfspeechrecognizer?utm_source=chatgpt.com "SFSpeechRecognizer | Apple Developer Documentation"
[6]: https://developer.apple.com/documentation/vision/recognizing-text-in-images?utm_source=chatgpt.com "Recognizing Text in Images"
[7]: https://developer.apple.com/videos/play/wwdc2020/10022/?utm_source=chatgpt.com "Create a seamless speech experience in your apps ..."
[8]: https://developer.apple.com/documentation/Speech/recognizing-speech-in-live-audio?utm_source=chatgpt.com "Recognizing speech in live audio"
[9]: https://developer.apple.com/documentation/swift-playgrounds/project-capabilities?utm_source=chatgpt.com "Requesting access to capabilities for your app playground"
[10]: https://developer.apple.com/help/app-store-connect/manage-app-accessibility/voiceover-evaluation-criteria/?utm_source=chatgpt.com "VoiceOver evaluation criteria - App Store Connect - Help"

