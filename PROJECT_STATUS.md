# JanDwar — Project Status

**SIH 2026 · PS 26097** · app **v2.9 (versionCode 11)**
Last updated: **2026-11-27**

Every number here was re-derived from the assets and the running code on the
date above. Where something is unverified it says so.

---

## 1. Where we are

The Android app is **feature-complete against the problem statement and works
fully offline**. Offline is not the fallback — it is the tested primary path.
The IVR is **live and answering**. WhatsApp is **code-complete but not
connected to a Meta Business account**.

| PS requirement | Status | Where |
|---|---|---|
| Multilingual voice conversation, not form-filling | ✅ | `ConversationEngine`, `InterviewFlow`, 6 languages |
| Dialect / code-mixed speech | ✅ | 3,596 lexicon forms — native, romanised, misspelled |
| Empathetic, natural tone | ✅ | rotating phrasings, acknowledgement before each question |
| Education | ✅ | in-progress vs completed vs dropout |
| Family / traditional occupation | ✅ | kept distinct from current livelihood by design |
| Current livelihood | ✅ | |
| Skills & interests | ✅ | 10 interest keys + free-text skills |
| Mobility / physical constraints | ✅ | 3 mobility bands, sentinel for "no problem" |
| Self-employment vs wage preference | ✅ | strength ladder, not a binary keyword |
| Local economic reality | ⚠️ partial | **52 of 186** districts carry a written note |
| NSQF-aligned recommendations | ✅ | 476 roles, 13 sectors |
| Skill-gap identification | ✅ | education gate + bridge-course wording |
| Region-specific opportunity | ⚠️ partial | tied to the 52 notes above |
| Explainability | ✅ | every point scored emits a `MatchFactor` |
| Works in low-connectivity | ✅ | zero network calls end to end in the app |
| IVR for non-smartphone users | ✅ live | `jandwar.onrender.com`, 9 hops, 6 languages |
| WhatsApp voice notes | ⚠️ built, not connected | needs `WHATSAPP_TOKEN` + phone number ID |

### Numbers

| | |
|---|---|
| APK | ~20.5 MB · minSdk 24 · targetSdk 35 · `in.jandwar.app` |
| NSQF roles | **476 usable** (540 source rows, 64 malformed rows filtered) |
| Sectors | 13, all GIA-eligible |
| Training centres | **660** — 294 CONFIRMED · 350 LIKELY · 16 UNVERIFIED · 392 with a phone number · **660/660 carry a source URL** |
| States | 5 — TN, KL, KA, AP, UP |
| Districts | **186** (184 with a centre) |
| District economy notes | **52 of 186** |
| UI strings | **154 keys × 6 languages** |
| NLU lexicon | 3,596 forms / 38 categories / 363 district aliases |
| Interview slots | 9 |
| Code | 34 Kotlin files (9,372 lines) · 36 Python files (8,954 lines) |
| Automated assertions | **439** across four suites, all green |

---

## 2. What the offline engine actually handles

* **Multi-slot extraction** — *"I studied up to 10th, my family does dairy
  farming in Erode"* fills education, family occupation, district **and** state
  in one turn.
* **Completed vs in-progress education** — "college 2nd year" is Class 12
  completed and a current student, not a graduate.
* **Ambiguity guards** — "up to 10th" is not Uttar Pradesh; "I speak Tamil" is
  not Tamil Nadu. Short state forms (TN/AP/UP) only count as whole tokens while
  the state question is being asked.
* **State before district, always** — the district is resolved only inside the
  chosen state. Hassan, Bijapur, Pratapgarh, Balrampur and Aurangabad exist in
  more than one state.
* **Negation and specificity** — longest-match, so "anywhere in my district"
  and "anywhere in the state" are different answers.
* **"No" is an answer** — the constraints slot stores a sentinel rather than
  staying blank and re-asking.
* **Cross-slot protection** — only the slot being answered may overwrite;
  everything else may only fill a gap. Family occupation and current livelihood
  are explicitly prevented from filling each other.

---

## 3. Automated verification

Four suites, all green, all runnable offline from the repo root:

```
python3 tools/audit.py            39/39   whole-app functional audit
python3 tools/check_answers.py   353/353  realistic spoken answers
python3 tools/check_nlu.py        31 cases, 2906/2906 lexicon forms
python3 tools/check_telephony.py  16/16   IVR audio format conversion
```

`tools/audit.py` drives the real engine, not a mock. It covers asset integrity
and counts, every centre carrying a source URL, all 186 districts resolving
from native-script and colloquial names, a complete nine-slot interview in each
of the six languages, the recommender across every district × 4 profiles (744
runs), Kotlin/Python parity on district aliases, slot order and the sector map,
that no API key sits in the source, and that **no catalogue count is typed into
UI copy** instead of being substituted at render time.

---

## 4. Known gaps, honestly

| # | Gap | Impact | Effort |
|---|---|---|---|
| 1 | **Two server codebases have diverged.** `JanDwar/server` and `JanDwar-IVR-WhatsApp/server` differ in 7 of 13 files, each holding work the other lacks: the deployed repo has the better `ivr.py` (647 vs 277 lines) and `speech.py` (395 vs 201); this repo has the corrected districts, the richer `nlu.py` and the only copy of `adapters/telephony.py` | A fix is not a fix until you choose which repo it lands in | 2–3 days to merge and make one canonical |
| 2 | **The live service still serves 187 districts.** The AP correction has not been pushed to the deployed repo | The phone line contradicts the app and the deck | One data copy + push |
| 3 | **A completed profile is never stored anywhere.** The app keeps only settings in `SharedPreferences`; the server keeps sessions in memory with a 1-hour TTL. No database, no export, no CSV | The interview produces a recommendation and then forgets the person. This is the missing half of the product | 1–2 weeks |
| 4 | **The recommender's Kotlin/Python parity is maintained by hand.** `audit.py` checks aliases, slot order and sectors — not the 21 scoring weights. They match today, verified manually | App and IVR could silently recommend different courses for the same profile with every test still green | Half a day to add the check |
| 5 | **The `note` field — the user-facing "why this trade here" sentence — exists for only 52 of 186 districts.** The other 134 have a `livelihood_notes` field that no code reads: internal research shorthand ("KVK present; RSETI exists per SLBC, sponsor not captured"), median 81 chars, not written for a beneficiary | "Why this trade here" falls back to the centre name for 134 districts | 1 writing pass, not a research pass — the institution research is already done, it just has to be turned into one readable sentence per district |
| 6 | 350 of 660 centres are LIKELY, not CONFIRMED | Labelled honestly, but a reviewer may probe | Phone-verify 20–30 |
| 7 | 90 of 476 roles have no NSQF level and 96 no notional hours in the source (27 lack both) | Shown as "—" rather than invented; ranking uses a neutral fallback | Source the missing QP metadata |
| 8 | 64 malformed rows in the source catalogue are filtered, not fixed | 476 shown instead of 540 | Clean the source data |
| 9 | Offline speech **recognition** depends on the handset having the language pack | Tamil/Telugu ASR may fall back to network on a bare phone | Pre-install packs on the demo phone and say so out loud |
| 10 | No analytics | No evidence of what users actually say | Deliberately out of scope until a pilot |
| 11 | **Device testing is done by you, not in CI** — every build ships to a real Android phone and is tested there | Mic, TTS voices and ASR language packs are device-specific | Report the symptom, not a diagnosis |

### Not a gap, but say it accurately

`server/app/adapters/llm.py` is an **optional Ollama overlay** — local,
open-source, no API key, **disabled by default** (`JANDWAR_OLLAMA=false`, and
the live service reports `"available": false`). It may only help extract slot
values; it is architecturally forbidden from choosing a course. Groq is gone
entirely and `audit.py` asserts `config.json` must not exist.

---

## 5. What to do next, in priority order

### P0 — structural

1. **Make one server canonical.** Port the deployed repo's `ivr.py` and
   `speech.py` into `JanDwar/server`, reduce `JanDwar-IVR-WhatsApp` to a deploy
   mirror. One place to fix a bug, one place to run the tests.
2. **Push the district correction** so the live service reads 186 / 184.
3. **Assert the 21 recommender weights match** between Kotlin and Python in
   `tools/audit.py`.

### P1 — close the loop

4. **Persist the profile on device** (Room or a JSON file), add a history
   screen and a share/export action.
5. **`POST /api/profile`** to store a completed profile server-side, and
   **`GET /api/profiles.csv`** for a district officer.
6. **A minimal officer view** — one page, profiles by district, recommended
   role and centre. It does not need to be pretty; it needs to exist.

### P2 — honesty debt

7. District economy notes from **52 → 186**.
8. Phone-verify a sample of the 350 LIKELY centres and promote them.
9. Source the missing NSQF metadata; fix the 64 malformed rows.

### P3 — real deployment

10. WhatsApp live (Meta token + verified number) — the code is already waiting.
11. Move hosting to an Indian region. Render's free tier is Oregon.
12. An Indian DID number, so the IVR is not a US trial line and the 10-hop cap
    goes away.
13. Pilot instrumentation — completion rate, slot retry rate, districts
    returning no centre.

### Explicitly *not* worth doing

* **More states.** Depth beats breadth when someone picks one district and
  probes.
* **Swapping the on-device NLU for a bundled small LLM.** The lexicon engine is
  faster, testable, and every decision it makes can be explained. That
  explainability is the product.

---

## 6. How to pick this up again

```bash
# tests — run after ANY vocabulary or data change
python3 tools/audit.py && python3 tools/check_answers.py && python3 tools/check_nlu.py

# vocabulary change
#   edit work/lexicon_extra.py → python3 work/gen_lexicon.py → run both suites
# UI copy change
#   edit work/gen_i18n.py → python3 work/gen_i18n.py
#   (never type a catalogue count into copy — use %1 and substitute in Kotlin)
# interview script change
#   edit ai/InterviewFlow.kt → python3 tools/extract_flow.py   (syncs the server)

./gradlew :app:assembleDebug
```

`CHANGES.md` records the symptom, the real cause and the fix for each entry.
Read entry 65 before touching asset deserialization and entry 66 before
touching the state/district flow.

> **Note on `tools/gen_i18n.py`** — it is an older duplicate of
> `work/gen_i18n.py`. `work/` is the canonical generator and reproduces the
> committed `i18n.json` exactly. Do not run the `tools/` copy.

---

## 7. Still outstanding from earlier

* ~~Revoke the leaked Groq key~~ — done; Groq removed entirely.
* The key remains in this repository's **git history**. If that matters,
  rewrite history with `git filter-repo` or push a fresh repo.
