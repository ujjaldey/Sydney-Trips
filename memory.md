# Memory

## Purpose
This file stores a persistent record of our conversations, decisions, preferences, and context so I can refer back to it whenever required.

---

## Session Log

### Session 1 — 2026-08-07
- User asked me to create this `memory.md` file.
- This file will be used to capture all future conversations and context for reference.

---

## About the User

- **Name:** Ujjal
- **Travels with:** Wife (both are photographers).

---

## Travel Preferences

- Both are photographers — trips should be photography-oriented to capture good photos.
- **Ujjal's photography genres:** **landscape, people and street** (confirmed 2026-09-26; the earlier "pickle photography" note was a typo for this mix).
- Enjoy walking in nature trails and light hiking.
- Prefer to avoid overly touristy places.
- Like trips that are simple, quiet, and close to nature.
- **Dislikes forests / rainforest walks** (confirmed 2026-09-26) — prefers open coast, rock formations, water, headlands and character towns. Rainforest-waterfall routes (e.g. Somersby Falls/Girrakool) should be avoided.

---

## Travel Plans

### Sydney Trip — August/September 2026
- Ujjal is planning trips in and around Sydney.
- **Dates:** 28 August 2026 to 6 August 2026 *(note: end date appears to be a typo — likely 6 September 2026; needs clarification)*

---

### Trip 1 — Blue Mountains (First Weekend)
- **When:** First weekend of the trip (likely Sat 29 – Sun 30 Aug 2026).
- **Starting point:** Strathfield (user said "Stratfield", likely Strathfield, Sydney).
- **Transport:** Driving from Strathfield to Blue Mountains.
- **Day 1 (morning):** Depart Strathfield in the morning, drive to Blue Mountains.
- **Accommodation:** Rent a BnB or a decent hotel, staying overnight.
- **Day 2:** Roam around in the morning, then drive back to Strathfield by afternoon or evening.

---

## Working Files

- **`Blue Mountain Trip.md`** — the FINAL planner document for the Blue Mountains trip. Created 2026-08-07. Contains: blog research (Gary P Hayes, Walk My World, NSW NPWS, My Katoomba, + more), a 2-day itinerary (Sat 29 / Sun 30 Aug), accommodation shortlist, photo-spot table, logistics, packing list, and to-do checklist. User wants this as the final planning doc — keep it updated.
- **`memory.md`** — this file; captures conversation history and context.

---

## Session 2 — 2026-08-07 (Blue Mountains research)
- User asked me to search the internet for blogs by like-minded travellers (photographers/nature lovers, last couple of years) about the Blue Mountains, and document everything in a single markdown file `Blue Mountain Trip.md` to use as the final trip planner.
- Researched and documented: Gary P Hayes (landscape photographer local), Walk My World (hiking couple), NSW National Parks blog, My Katoomba (local hosts), plus Logds.com, Australia for Beginners, Girt By Sea Photography, Momentslog, Australian Photography, George Wheelhouse, Jay Evans.
- Key planning inputs captured: trip is winter (late Aug) — cold (~0–3°C mornings), strong waterfalls, dramatic skies; best sunrise = Govetts Leap/Narrow Neck; best sunset = Lincoln's Rock; recommended quiet walks = Valley of the Waters, Grand Canyon Loop, Minnehaha Falls, Fairy Bower, Rocket Point.
- Open item still pending: confirm trip end date (28 Aug → 6 **Aug** is a typo — likely 6 Sep).

---

## Google Docs Integration (in progress)
- **Goal:** Replace/augment markdown output with direct updates to Google Docs. User wants the Blue Mountains planner maintained as a Google Doc.
- **Decisions made (2026-08-07):**
  - Auth method: **OAuth desktop app** (docs owned by user's own account, appear in their Drive).
  - Config scope: **Global config** (`~/.config/opencode/opencode.json`).
  - MCP server: **`@a-bonus/google-docs-mcp`** (npx, tools: docs_create, docs_read, docs_append_text, docs_replace_text, etc.; token stored at `~/.config/google-docs-mcp/token.json`).
- **User still needs to do (Google Cloud Console):** create project, enable Google Docs API + Drive API, configure OAuth consent screen, create OAuth Client ID (Desktop app), and share the Client ID + Client Secret (or the downloaded JSON).
- **My next steps (after user confirms):**
  1. Add `mcp.google-docs` block to `~/.config/opencode/opencode.json` (keep existing Ollama provider).
  2. Run `GOOGLE_CLIENT_ID=... GOOGLE_CLIENT_SECRET=... npx -y @a-bonus/google-docs-mcp auth` (opens browser for one-time approval).
  3. Restart opencode; recreate `Blue Mountain Trip` content as a Google Doc and keep updating it there.
- Keep `memory.md` as the canonical conversation log; `Blue Mountain Trip.md` may become a local mirror.

### OUTCOME — 2026-08-07 (Google Docs setup ABANDONED)
- User got stuck on the Google Cloud OAuth consent screen (new "Google Auth Platform" UI — test users live under `https://console.developers.google.com/auth/audience`, publishing status must be "Testing"). Could not get it working.
- **Decision:** User chose to continue with the LOCAL MARKDOWN FILE approach. Google Docs integration is dropped for now.
- Cleanup done: removed the `google-docs` MCP block from `~/.config/opencode/opencode.json` (config restored to original). Credentials file `~/.config/opencode/google-oauth.json` still exists on disk — user may delete it if not needed.
- **Blue Mountain Trip.md remains the FINAL planner** and will be maintained as markdown going forward.

### Planner content preferences (2026-08-07)
- User asked to REMOVE from `Blue Mountain Trip.md`: **Packing List, Notes & To-Do, and Driving / Logistics** sections (and their TOC entries). The planner should focus on: blog research, itinerary, accommodation, and photo spots/nature walks.
- Do not re-add those sections unless the user asks.

### Accommodation recommendations (2026-08-07)
- User asked for BnB or decent hotel with **private room + private bathroom**. Updated `Blue Mountain Trip.md` → Accommodation section with detailed options (source: Walk My World first-hand guide updated Apr 2026; My Katoomba cottages).
- **BnBs/cottages:** Rosebud Cottage (Katoomba, 2br/private bath, quiet, ~5 min walk to town), Leura Hideaway (Airbnb, private apt for 2, hot tub), Whispering Pines (Wentworth Falls), Foys Folly (Megalong Valley, remote/rural).
- **Hotels (en-suite):** Lilianfels (Katoomba, luxury), Parklands (Blackheath, quiet luxury), Hydro Majestic (Medlow Bath), Fairmont (Leura), Kyah (Blackheath boutique), Metropole (Katoomba budget), Blackheath Motor Inn (budget), Katoomba YHA (budget private en-suite).
- Note flagged: The Carrington (Katoomba) cheaper wing has a separate private bathroom, not attached — book ensuite if staying there.

---

## Session 3 — 2026-09-26 (Northern Sydney / Central Coast road trip — DRAFT)
- User has another weekend: **Sat 3 – Sun 4 Oct 2026**, and wants a road trip **north of Sydney**. This time **solo** (wife not coming).
- Interests stated: **landscape photography**, plus (as typed) "**pickle photography**" — *unconfirmed / likely typo — to clarify*. Loves **natural scenic places, rock pools and natural rock formations**. **Beaches are OK but normal touristy beaches to avoid.**
- Asked me to (1) give route/place **options in chat first**, and (2) create a new markdown file with a **draft plan**, following the format of the Blue Mountains and South Coast planners.
- **Created:** `Northern Sydney & Central Coast Trip.md` — DRAFT. Contains 3 route options + a recommended blend, sun/tide planning, spot priority table, accommodation shortlist, practical notes (fees/gates/alerts), references.
- **Three options drafted:**
  - **A — Ku-ring-gai Chase & Hawkesbury** (closest, ~1 hr; sandstone, rock engravings, west-facing sunsets).
  - **B — Bouddi & Brisbane Water** (~1.5 hr; cliffs, hidden beaches, rainforest waterfalls).
  - **C — Munmorah, Sea Caves & Blowholes** (~2 hr; best natural rock formations — Wybung Head, Snapper Point, Ghosties Beach/Pink Cave).
  - **Recommended:** B + C blend, tide-aligned (Day 1 forest/bays; Day 2 Munmorah caves at the Sun 4 Oct ~8:53 am low).
- **UPDATE 2026-09-26:** User clarified the genres are **people + street + landscape** (not "pickle"), and **dislikes forests**. So:
  - **Option B (Bouddi & Brisbane Water) dropped** — its highlights are the rainforest waterfalls.
  - **⭐ Recommended now = Option C (Munmorah, Sea Caves & Blowholes)** — best natural rock formations, no forest, minimal touristy beaches, plus a full people/street Saturday.
  - Added **Terrigal Beach Markets (Sat 3 Oct, 9 am–3 pm — first Saturday monthly)**, **Long Jetty** street art + **wharf sunset over Tuggerah Lake**, and **The Entrance pelican feeding** as the street/people content.
  - Runner-up = **Option A (Ku-ring-gai & Hawkesbury)** — shorter drive, strong street at Brooklyn/Wisemans Ferry, sandstone (not forest).
- **Key facts confirmed:**
  - DST starts **2 am Sun 4 Oct 2026** (Sat = AEST, Sun = AEDT).
  - Sun: Sat 3 Oct sunrise 5:30 am / sunset 5:59 pm (AEST); Sun 4 Oct sunrise 6:28 am / sunset 6:59 pm (AEDT).
  - Central Coast tides: Sat low 6:34 am, high 1:18 pm, low 8:22 pm. Sun high 3:25 am, **low 8:53 am**, high 3:34 pm, low 10:38 pm.
  - Ku-ring-gai Chase is **open** on these dates — the 25 Sep–13 Oct closure is only **Jacobs/Jacombs Trail**; roadworks delay Ku-ring-gai Chase/Bobbin Head Rd 7 am–5:30 pm.
  - West Head gates: close **6 pm Sat 3 Oct** (AEST) but **8:30 pm Sun 4 Oct** (DST begins) — no Saturday sunset inside West Head.
  - Fees: Ku-ring-gai Chase $12/vehicle/day; Bouddi & Brisbane Water $8/vehicle/day.
  - Warrah Trig Road closed to vehicles; Upper Gledhill Falls access unsafe; Berowra track partially closed; 1080 baiting active in Bouddi/Brisbane Water/Munmorah/Wyrrabalong.
- **Next step:** user to pick an option → expand the chosen route into a full planner (image embeds, per-spot photo notes, driving legs, exact timing), matching the other two files.

---

## Session 4 — 2026-09-26 (Newcastle + Port Stephens chosen — FINAL for this weekend)
- User then pasted their own suggested route (**Newcastle + Port Stephens**) and asked to "club" it, stipulating a **relaxed trip**: drive, visit only a few good places, relax — **no rush**.
- Also clarified: **driving up to ~3 hours from Sydney is fine.** So anything beyond ~3 h is out.
- **Created:** `Newcastle & Port Stephens Trip.md` — final planner for this weekend (relaxed 2-day).
  - **Day 1 (Sat 3 Oct):** Strathfield → coffee at Saddles (Mount White) → **Bogey Hole** → **Bathers Way / Memorial Walk** → **Merewether Ocean Baths** → drive to **Shoal Bay** (overnight) → sunset at Nelson Bay marina / Gan Gan Lookout.
  - **Day 2 (Sun 4 Oct):** Shoal Bay → **Tomaree Head summit** → **Zenith Beach** → **Fingal Bay** (low ~8:34 am) → optional **Anna Bay / Birubi Point dunes** → Strathfield.
  - 3 core stops/day, long lunch, afternoon check-in — deliberately relaxed.
  - **Seal Rocks excluded** (~3 h 20 m, too far). Sugarloaf Point/Seal Rocks listed as "out of range".
  - Central Coast rock spots kept as **optional en-route add-ons** (Norah Head = best single add-on, at sunset on the way home; Catherine Hill Bay; The Entrance/Long Jetty). Warned that bolting on Munmorah caves would make it rushed.
- **Marked** `Northern Sydney & Central Coast Trip.md` as **superseded (options/alternates)** with a note pointing to the Newcastle + Port Stephens file.
- **Key facts for this route:**
  - Sun — Sat 3 Oct: Newcastle sunrise 5:29 am / sunset 5:57 pm; Port Stephens 5:26 am / 5:55 pm (AEST). Sun 4 Oct (AEDT): Newcastle 6:28 am / 6:57 pm; Port Stephens 6:25 am / 6:55 pm.
  - Tides — Newcastle Sun low **8:51 am** (0.25 m); Port Stephens Sun low **8:34 am** (0.22 m). Sat lows ~6:16–6:31 am.
  - Bogey Hole: calm + low–mid tide only. Fingal Spit: do not cross on a rising tide. Anna Bay beach driving needs a Worimi Conservation Lands permit (~$33/3-day, 2026).
  - Drive legs: Strathfield→Newcastle ~2 h; Newcastle→Shoal Bay ~1 h; Anna Bay→Strathfield ~2 h 50 m. All free except Anna Bay permit.
- **Files now in the trip folder:** `Blue Mountain Trip.md`, `South Coast Trip.md`, `Northern Sydney & Central Coast Trip.md` (alternates), `Newcastle & Port Stephens Trip.md` (chosen), `memory.md`, `SKILLS.md`, `Car.xlsx`.
- **UPDATE 2026-09-26:** User does **not want adventure sports** (no dune 4WD/sandboarding/quad bikes/camel rides) — wants to **visit, look, relax, take photos, eat good food**. Actions:
  - Removed Anna Bay dune driving from the plan; replaced with the **drive-up Gan Gan Lookout**.
  - Added a dedicated **"Good Food & Coffee"** section (Newcastle: One Penny Black, Estabar, Three Monkeys, Merewether Surfhouse, Scratchleys, Noah's, The Prince of Merewether; Port Stephens: Little Beach Boathouse, Shoal Bay Country Club, Inner Light Tea Rooms, Rick Stein at Bannisters).
  - Added a dedicated **"Photography Opportunities — Shot List"** section (landscape / people / street / detail-macro) with best-light and tide windows, plus gear notes and three signature frames (Bogey Hole, Memorial Walk bridge, Fingal Bay rock shelf + lighthouse).
  - Tomaree Head marked **optional** (a walk, not a sport).
- **Preference noted:** user is interested in **good food / relaxed dining** as part of trips, and wants **explicit photography opportunities** called out.

---

## Session 5 — 2026-09-26 (Newcastle + Port Stephens FINAL planner built)
- User asked for the **full final planner** in the **same template as `Blue Mountain Trip.md` and `South Coast Trip.md`**, with **embedded images + image links**, all details, **Google Maps**, **best time considering sunrise/sunset & high/low tide**, **budget accommodation** (~8/10 rating, cheap), and **budget lunch/dinner** options.
- **Rebuilt `Newcastle & Port Stephens Trip.md` as the full final planner** (template-matched): meta block, nested TOC, Route Overview (code block + prose + departure + Day 1/Day 2 Google Maps), Day 1 & Day 2 sections with Sun & Tide tables, per-spot sections (description + **Photo style / Best time / Access / Parking / Crowds / Verdict**), Photography shot list, Food & Coffee, Budget Accommodation shortlist, Master Stop List + priority summary, Practical Notes, References (Official / Blogs / Image Sources), final note.
- **Images:** embedded Wikimedia Commons photos (verified via API) for Bogey Hole, Newcastle Beach (Bathers Way), Newcastle Memorial Walk, Merewether Ocean Baths, Nobbys Head, Shoal Bay/Port Stephens headlands, Zenith Beach, Fingal Bay, Gan Gan Lookout; each spot also has a **Google Images** heading link (same as other files).
- **Accommodation (budget shortlist):** **Seabreeze Hotel, Nelson Bay** (recommended, ~8.2, ~$105–130), Admiral Nelson Motor Inn (~$113–150), Peninsula Nelson Bay Motel, Shoal Bay Holiday Park, Fingal Bay Holiday Park. (Prices/ratings indicative — verify for Sat 3 Oct 2026; note it's a long weekend, book early.)
- **Budget food:** Newcastle — Saddles (Mt White), One Penny Black, Estabar, Serambi (Darby St), The Etna, Shams Afghan Kebab, Newy Burger Co, pub lunch specials. Port Stephens — Bub's Famous Fish & Chips, Red Neds Pies, Essence Cafe, The Little Nel, Nelson Bay Golf Club, Shoal Bay Country Club.
- **Final shape:** Day 1 = Saddles breakfast → Bogey Hole → Bathers Way + Memorial Walk → Merewether Baths → Shoal Bay (overnight, sunset). Day 2 = Tomaree (optional) → Zenith → Fingal Bay (low ~8:34 am) → long lunch → Gan Gan Lookout → home. 9 must-go; Tomaree + Norah Head optional; Anna Bay dunes + Seal Rocks dropped.
- **Trip folder now:** `Blue Mountain Trip.md`, `South Coast Trip.md`, `Northern Sydney & Central Coast Trip.md` (alternates), `Newcastle & Port Stephens Trip.md` (final), `memory.md`, `SKILLS.md`, `Car.xlsx`.
---

## Session 6 — 2026-09-29 (Newcastle/Port Stephens planner revised: Morpeth base, toll-free, natural-only)
- **Overnight changed to The Royal Hotel Morpeth** — 97 Swan St, Morpeth NSW 2321 · (02) 4937 4336. Plan reworked: **check in at Morpeth on Day 1**, **check out 10:00 am Day 2**. Morpeth is ~40 min to Newcastle, ~50 min to Nelson Bay — used purely as a base (not as a sightseeing stop).
- **Routing must be toll-free.** Route: **Pennant Hills Rd (A28) → M1 Pacific Motorway → Hunter Expressway (M15) → Morpeth**; return via M1 + exit Pennant Hills Rd before NorthConnex. **Google Maps links rebuilt with a Pennant Hills Rd waypoint** to force the toll-free route (also add "Avoid tolls" toggle in-app). No tolls north of Sydney.
- **New hard preferences:** EXCLUDE **memorials, historic places and museums**; prefer **natural & scenic** — **mountains or ocean**, but **no waterfalls and no forest** (also still **no adventure sports**).
  - Dropped: Newcastle Memorial Walk (memorial), Nobbys (historic), Morpeth Heritage Walk (historic), all museums.
  - Kept/led with natural stops: **Bogey Hole rock pool, Bathers Way cliffs, Merewether Ocean Baths, Bar Beach/Dixon Park headland, Hunter River (Morpeth) blue hour, Fingal Bay rock shelf, Zenith Beach, Tomaree Head, Gan Gan Lookout**; added optional **Mount Sugarloaf Lookout** as the one "mountain" viewpoint.
- **Images standardised** to match the other files: `https://commons.wikimedia.org/wiki/Special:FilePath/<File>.jpg?width=400`. Verified every URL returns HTTP 200. Upgraded sample images: Tomaree = *View from Tomaree Head Summit.jpg*; Zenith = *Zenith Beach - panoramio.jpg*; Fingal Bay = *Fingal Bay - panoramio.jpg*; Morpeth = *Morpeth Bridge over the Hunter River (2).jpg*. Mount Sugarloaf has no free Commons image → Google Images link only.
- **Final shape:** Day 1 = toll-free drive → **Morpeth check-in** → Bogey Hole → Bathers Way → Merewether Baths → (optional Bar Beach headland / Mount Sugarloaf) → Morpeth river blue hour + dinner at the hotel. Day 2 = **check out 10:00** → Fingal Bay (catch tail of the ~8:34 am low) → Zenith Beach → Tomaree (optional) → long lunch → Gan Gan Lookout → toll-free home.
- Sun/tides unchanged: Sat sunrise 5:29 am / sunset 5:57 pm; Sun sunrise 6:28 am (AEDT) / sunset 6:57 pm; Sunday Port Stephens low **8:34 am**, Newcastle low 8:51 am.
- Also earlier (same weekend) captured the user's "Raff list" of Sydney/NSW ideas — mostly Sydney day trips or separate multi-day trips; offered to file them but not yet created.
- **UPDATE 2026-09-29 (Day 1 & Day 2 order fixed):**
  - **Day 1 reordered:** no check-in first. Newcastle coast first (**Bathers Way → Bogey Hole → Merewether Baths**) → then **Morpeth check-in (~3 pm)** → **Mount Sugarloaf sunset (5:57 pm)** → back to Morpeth for dinner.
  - **Day 2 (cannot check out early):** leave Morpeth **5:00 am** → **Fingal Bay sunrise (6:28 am AEDT)** + **rock shelf at the ~8:34 am low** → **Zenith Beach** → breakfast (Shoal Bay/Nelson Bay) → optional **Gan Gan Lookout** → **back to Morpeth to check out (~11:45 am)** → one south-bound stop (**The Skillion, Terrigal** or **Catherine Hill Bay**) → Strathfield. The Morpeth return is accepted as the necessary leg (user can't check out before dawn).
  - Day 2 map updated to include the return to Morpeth. Reminder: **DST starts 2 am Sun 4 Oct** → sunrise 6:28 am AEDT.
  - Driving: Day 1 ~3h30m; Day 2 ~5h (incl. sunrise return).
  - **Saddles (Mount White) breakfast restored** to Day 1 (was dropped by mistake during the reorder). Day 1 now: depart 8:00 → **Saddles breakfast ~9:00** → Newcastle coast (Bathers Way → Bogey Hole → Merewether) → Morpeth check-in → Mount Sugarloaf sunset → dinner. Day 1 map updated to include Saddles.
  - **Google Map links converted to the Maps URL API with `avoid=tolls`** (e.g. `https://www.google.com/maps/dir/?api=1&origin=...&destination=...&waypoints=...&travelmode=driving&avoid=tolls`) so toll avoidance is built into the link — no manual toggle and no fake Pennant Hills Rd waypoint. Waypoints joined with `%7C`.

---

## Session 7 — 2026-09-30 (hotel moved to Lambton Park Hotel; Newcastle-focused redesign)
- **New hotel: Lambton Park Hotel** — 19A Morehead St, Lambton NSW 2299 · (02) 4956 1376 · Booking ~7.8 (309 reviews). ~10 min to Merewether, ~12 min to Newcastle East, ~12 min to the Foreshore.
- **New places the user wants (from their WhatsApp list):** Memorial Walk, King Edward Park Lookout, Newcastle Beach, Newcastle Ocean Baths, Nobbys Beach, Darby Street, Merewether Ocean Baths, Merewether Beach, Newcastle Forehore. (Memorial Walk re-added despite the earlier "no memorials" rule — user explicitly requested it.)
- **User guidance:** don't need to cover all; remove uninteresting ones; **no rush — few places, enjoy them.**
- **Redesigned `Newcastle & Port Stephens Trip.md` as a Newcastle-focused relaxed planner** (file kept, title now "Newcastle Trip — Final Planner"):
  - **Day 1 (Sat):** Strathfield → Saddles (Mount White) breakfast → **Nobbys Beach → Newcastle Beach → Newcastle Ocean Baths** → **Darby Street** lunch/street → **Lambton Park Hotel** check-in → **Newcastle Foreshore / Honeysuckle sunset** (west-facing; replaces Mount Sugarloaf) → dinner.
  - **Day 2 (Sun):** **Merewether Beach + Ocean Baths sunrise (6:28 am AEDT)** → **Memorial Walk** → **Bogey Hole** at the **~8:51 am low tide** (calm) → **King Edward Park Lookout** → breakfast → check out Lambton → Strathfield.
  - Dropped: Bar Beach (overlaps), Mount Sugarloaf (wrong aspect), **Port Stephens deferred** (1 hr north of Lambton — moved to an "optional extension" section).
  - All new spots have embedded Wikimedia images (Special:FilePath, verified 200) + Google Images links, except Darby Street/Saddles (no free image → link only).
- **File name note:** file is still `Newcastle & Port Stephens Trip.md` though the trip is now Newcastle-only — offered to rename to `Newcastle Trip.md`.
- **UPDATE 2026-10-01 — Catherine Hill Bay added:** user recalled the "long jetty" place and confirmed it should be the **Day 2 sunrise** spot.
  - **Catherine Hill Bay** (Wallarah Jetty, Lake Macquarie) = long coal jetty into an **east-facing** sea → **sunrise**. ⚠️ Jetty is **structurally unsound and scheduled for demolition** — never climb on it; shoot from the beach.
  - **Also added as a Day 1 daylight scout** (the user asked) — it sits **on the drive from Sydney to Newcastle**, so it's a no-detour stop for a recce before the sunrise.
  - New Day 2: Lambton → **Catherine Hill Bay sunrise (6:28 am)** → north to **Memorial Walk** → **Bogey Hole (low ~8:51 am)** → **King Edward Park Lookout** → breakfast → Lambton check-out → Strathfield.
  - Day 1 now also includes **Merewether Beach & Ocean Baths** (afternoon) and the Catherine Hill Bay scout; maps updated (both days include Catherine Hill Bay); added a Wikimedia sunrise-at-the-jetty image (verified 200).
  - Reminder note: **Long Jetty (Central Coast, Tuggerah Lake)** is the long jetty but faces **west → sunset**, so it was not used for sunrise.
- **UPDATE 2026-10-01 (later) — Port Stephens kept as an on-the-day optional add-on:**
  - User: "I'm not going to climb the jetty, I will be taking photos from the beach" → jetty wording updated to a **beach shoot** (no climbing).
  - User wanted Port Stephens **kept in the plan** but as something they can **skip on the day**. Added **"Optional add-on — Port Stephens (skip if you can't make it)"** notes to **both** Day 1 and Day 2 flow sections, plus full spot sections (Fingal Bay, Zenith Beach, Gan Gan Lookout, Tomaree) with images. Master Stop List row updated to ⏭️ Optional.
  - Confirmed the **Lambton Park Hotel** IS in the doc (meta, check-in/check-out sections, accommodation table, references). User couldn't see updates — re-opened the file via browser preview.
  - File H1 restored to **"Newcastle & Port Stephens Trip — Final Planner"** to match the filename.
- **UPDATE 2026-10-01 (later still) — Day 2 checkout moved to after the sunrise:**
  - User: "from Catherine Hill Bay I'll back to the hotel checkout and then continue rest of the trip."
  - **New Day 2:** Lambton → **Catherine Hill Bay sunrise (6:28)** → **back to Lambton Park Hotel (check out ~8:45)** → Newcastle Memorial Walk → Bogey Hole (low ~8:51) → King Edward Park Lookout → breakfast → home.
  - Updated: Day 2 flow/timeline, Day 2 Google Map (Lambton now appears as the **first waypoint** after Catherine Hill Bay), TOC order, new **"Back to Lambton — Check Out"** section, removed the old end-of-day checkout section, accommodation check-out time (**~8:45 am**), key-tide check and final note.
- **UPDATE 2026-10-01 (final) — Port Stephens added to Day 1 as an OPTIONAL leg (in plan + map):**
  - User: "Mark it as optional but do add it... Do add in the map as well. I think day one would be good."
  - **Day 1 now includes (optional):** after Darby St lunch → **Fingal Bay → Nelson Bay → Gan Gan Lookout (sunset over the bay)** → then Lambton check-in (~7:30 pm).
  - Kept **in the Day 1 Google Map** (waypoints: Saddles, Catherine Hill Bay, Nobbys, Darby St, Fingal Bay, Nelson Bay, Gan Gan).
  - Marked **⏭️ Optional** everywhere (headings, verdicts, Day 1 flow `[optional]`, Master Stop List, priority summary). Priority summary now: **7 must-go, 2 quick, 5 optional**.
  - Fixed a stray corrupted link in the Master Stop List (Memorial Walk URL had a stray CJK string) → `Newcastle+Memorial+Walk+Anzac`.
  - Note: if they **skip** Port Stephens, the alternative Day 1 sunset is **Newcastle Foreshore / Honeysuckle** (west over the harbour).

---

## Session 8 — 2026-10-03 (Royal National Park — one-day trip)
- User asked whether **Royal National Park** could be done as a **one-day trip** from Strathfield (morning start, home by ~9 pm, driving). Answer: **yes**.
- **Created `Royal National Park Trip.md`** — set to **Sunday 4 October 2026**, depart Strathfield **8:00 am**, home ~9 pm. (I first drafted it for Sat 10 Oct; overwrote with the correct 4 Oct date.)
- User asked for **walking trails with distances** and **parking spots** — both added (Walking Trails table + Parking table + per-spot parking lines).
- **Key facts captured:**
  - **DST starts 2:00 am Sun 4 Oct 2026** (clocks +1 h) → sunrise **6:28 am**, sunset **6:59 pm** (AEDT).
  - Port Hacking tides Sun 4 Oct: **low ~8:48 am**, high ~3:31 pm, low ~10:37 pm → **daytime low is early morning; afternoon is high tide**.
  - Park hours **7 am–8:30 pm**, **$12/vehicle/day**, Visitor Centre Audley 02 9542 0648. Deer-control closures are **Mon–Thu overnight** (Sunday fine).
  - **Figure Eight Pools not practical this date** (needs mid-day low tide + low swell; would require leaving Sydney ~5:30 am) → marked optional/another-day.
- **Route:** Strathfield → **Bald Hill Lookout (Stanwell Tops)** → **Otford Lookout** → **Garie Beach** → **Wattamolla** → **WALK Wattamolla → Eagle Rock & Curracurrong Falls (2.3 km each way)** → **Governor Game Lookout** → **sunset at Stanwell Tops (6:59 pm)** → dinner → home. Google Map link built with `avoid=tolls`.
- Alternatives listed for other days: **Wedding Cake Rock** (Bundeena, fenced, 5 km return), **Karloo Pools** (Heathcote, 5 km return), Bundeena–Marley, Curra Moors, Bungoona.
- Images: Wikimedia (Special:FilePath, verified) for Figure Eight Pools, Wedding Cake Rock, Wattamolla, Garie, Eagle Rock, Otford; **Bald Hill has no free Commons image** (Google Images link only).
- **Trip folder now also includes:** `Royal National Park Trip.md`.

### Update — RNP plan expanded (Bundeena side + user's extra spots)
- User asked to add **Bundeena Beach, Jibbon Head, Shelley Beach** and "some other nice places".
- Added the **Bundeena side** to the plan: **Horderns Beach + Bundeena village**, the **Jibbon Loop Track** (~5 km, ~2 hr, easy — Jibbon Beach → Jibbon Head → Shelley Beach → Aboriginal engravings), and **sunset over Port Hacking** (Bundeena faces **west** — a real sunset over water).
- Confirmed **Wattamolla ↔ Bundeena is only ~25 min by car** (both branch off the main park road near Audley) — so both sides fit one day.
- User asked if **Marley Beach, Wedding Cake Rock, Eagle Rock** are worth it "just to hang out alone":
  - **Eagle Rock & Curracurrong** — best hangout (clifftop drama), 2.3 km each way from **Wattamolla**; cliff edges.
  - **Marley Beach** — the true "be alone" spot (wild, empty, no facilities/patrols), ~4 km each way from **Bundeena Drive**; **don't swim** (rips).
  - **Wedding Cake Rock** — worth seeing once but **fenced off** and a 10–15 min viewpoint (2.5 km each way from **Bundeena**), not a hangout; busy weekends.
- Added all three to the file (Walking Trails table + sections + parking). Advised picking **one** long walk.
- **Figure Eight Pools remains impractical for Sun 4 Oct** (daytime low ~8:48 am).
- **UPDATE (later) — user can only start after 8:00 am; wants Figure Eight Pools at the right tide:**
  - Confirmed **Sun 4 Oct does NOT work**: low ~8:48 am (8 am start → arrive pools ~11:30 am on a rising tide; evening low ~10:37 pm after park closes).
  - **Shifted the plan to Sunday 11 October 2026** (low ~3:39 pm) — 8 am start *and* Figure Eight Pools at low tide. **Sat 10 Oct (low ~2:55 pm)** is an equal option. Added “Why the Date Changed” section.
  - User wants: **breakfast in Bundeena** (Driftwood Cafe, Cafe Manna, Earth Thingz from 6 am) and to just “visit, sit, come back”.
  - **Sunset answer: Bundeena, not Bald Hill** — Bundeena faces **west over Port Hacking** (sun sets over water); **Bald Hill faces east** → sunrise/afterglow only.
  - New Day flow (Sun 11 Oct): 8 am depart → **Bundeena breakfast + Horderns Beach/village** (optional Jibbon stroll) → lunch → drive to **Garawarra Farm** → **Figure Eight Pools walk (6 km return) at the ~3:39 pm low** → back → **sunset at Bundeena (7:05 pm)** → dinner Cronulla → home ~9:30 pm.
- **FINAL UPDATE (this session) — user settled on 8 am start + full "menu" format:**
  - User: start **8 am from Strathfield**, **Bundeena breakfast first**, keep **Figure Eight Pools** in at its best time, **don't enter if water is high**, **map the car parks**, and in the detail give **walking/trekking distance + difficulty**; list **all** places so they can decide at run time what to skip.
  - Rewrote `Royal National Park Trip.md` as a **menu-style planner** (date back to **Sun 4 Oct**, 8 am):
    - New **"All Places — the Full Menu (parking + walking)"** table — every spot with its **parking** and **walk/trek distance + difficulty**.
    - **Google Map rebuilt to point at CAR PARKS**: Bundeena → Wattamolla car park → Garie Beach car park → Garawarra Farm car park → Bald Hill car park.
    - Per-place sections with **Walk / Parking / Difficulty / Verdict**, plus a **Suggested Core Route** (treat as menu).
    - **Sunset = Bundeena** (west over Port Hacking); Bald Hill noted as sunrise-only.
    - **Figure Eight Pools**: best time = low tide + low swell; **on 4 Oct the low is ~8:48 am** (too early after breakfast) → best done **10/11 Oct (afternoon low)**; explicitly "if the water is high, don't go down".
    - Added: Jibbon Beach, Jibbon Head Loop (incl. Shelley Beach), Wedding Cake Rock, Marley Beach, Bonnie Vale, Wattamolla, Eagle Rock, Garie, lookouts, Karloo Pools.
  - **FIX (user flagged confusion):** my "car park" waypoint names had reduced the map to only 5 dots. Restored **TWO maps**:
    - **Map 1 — Full route (every place)** — all places as visible waypoints: Bundeena, Jibbon Beach, Wedding Cake Rock, Marley Beach, Bonnie Vale, Wattamolla, Garie, Figure Eight Pools, Bald Hill.
    - **Map 2 — Car parks (parking version)** — same trip by car-park names for accurate nav (Bundeena ferry wharf, Jibbon St, Beachcomber Ave, Bundeena Drive car park, Wattamolla car park, Garie Beach car park, Garawarra Farm car park, Bald Hill car park).
    - Both `avoid=tolls`. Also added a "How the maps work" note at the top of the file.

---

## Session 9 — 2026-12-23 (Girrakool & Hunter Lavender Farm one-day trip — DRAFT planner)
- User asked for a new markdown planner for a **Sunday 27 December 2026** day trip from **Sydney Olympic Park (8:00 am)**: breakfast on the way → **Girrakool picnic area, Brisbane Water NP** → lunch → **Hunter Lavender Farm** (stay 2 hrs) → drive home; no set home time. Wants small detours suited to their interests and a sunset stop.
- **Created `Girrakool & Hunter Lavender Farm Trip.md`** — full day planner with booking checklist, toll-free maps, sun/light plan, hour-by-hour timeline, detailed stop notes, detours table, photo shot list, food, contingencies, practical notes and references.
- **Key planning facts:**
  - **Sunset is ~8:05 pm at Long Jetty**, not 8:30 pm (Broke 8:06 pm; Sydney Olympic Park 8:08 pm); civil twilight to ~8:35 pm. Plan puts them at Long Jetty 7:20–7:30 pm, for sunset 8:05 and colour until ~8:35.
  - **Saddles, Mount White** — 20 Ashbrookes Rd; Sunday 8am–5pm, breakfast to ~10:30; 10% weekend surcharge; booked as 9:00 am breakfast stop.
  - **Girrakool** — carpark 7am–8pm (DST); **$8/vehicle/day** via card machine or Park'nPay; Girrakool Loop **2 km, Grade 3, 30 min–1 hr**; Piles Creek Loop **partly closed** (west side between suspension bridge and Bundilla Lookout) while Girrakool Loop/picnic area stay open. Noted Girrakool is the one forest/waterfall stop, against their usual preference.
  - **Hunter Lavender Farm is at Broke** (125 Adams Peak Rd, not Pokolbin): open daily 10am–5pm, 5 Dec 2026–3 Jan 2027, closed 24/25/31 Dec and 1 Jan; **$16 adult / $9 child**, timed sessions (reported 60 min) → to stay 2 hrs book **two consecutive sessions** or confirm with farm. Official bloom update (18–22 Dec): largest field slow, **Riverina Field** blooming.
  - **Wollombi lunch** — **Myrtle & Stone** (2877 Wollombi Rd; Sunday 8am–2pm, book 12:45) primary; **Wollombi Tavern** backup (lunch to 3pm); **Wollombi General Store closed 25–27 Dec**. Magoony's in Broke closed 15 Dec–6 Jan.
  - **Sunset stop = Long Jetty wharf**, Tuggerah Parade (351 m jetty, west-facing; sunset 8:05 pm); early dinner 6:25–7:20 pm at Long Jetty Hotel / The Savoy / Jolly Good Indian (The Pelican closes 6pm Sunday). Backup: **Brooklyn** on Hawkesbury River (shorter drive home) or Broke at sunset.
  - **Toll-free loop ~390 km / ~6 hr driving**, route: SOP → Saddles → Girrakool → Wollombi → Lavender → Long Jetty → SOP; return exits M1 at Pennant Hills Rd before NorthConnex.
  - **Small detours:** Wollombi village/Brook Walk, Broke Village + McNamara Park (4 min from farm), Watkin's/Parry's Jetties for quieter sunset, Fernances Crossing optional, Brooklyn backup.
  - **Hill sunset alternative added:** **Mount Sugarloaf Lookout** (412 m, West Wallsend) — sealed drive-up road, free, picnic/BBQ/toilets, panoramic sunset over Hunter Valley then Newcastle/Lake Macquarie lights; 70 km / 1 hr 03 from lavender, 144 km / 1 hr 54 home; home ~10:25–10:35 pm. Replaces Long Jetty (similar total drive, ~20 min later home). Cautions: check NPWS Sugarloaf SCA alerts (subsidence closures/roadworks); no shops at summit. Other hills rejected/held back: Bimbadeen (unsealed, basic), Mount Bright/Pokolbin (rough, AWD), Finchley (unsealed, 4WD recommended), Warrah (road closed to vehicles, 3.2–4.9 km walk), Crackneck (east-facing, afterglow only).
- **Next step:** user to book lavender farm (2:30–4:30 pm, two sessions or farm confirmation), lunch (Myrtle & Stone 12:45), choose sunset (Long Jetty vs Mount Sugarloaf), and confirm holiday hours on 26 Dec.

---

## Session 10 - 2026-12-26 (Girrakool planner: details, nearby detours, sunset alternatives, photos, maps)
- User asked to **add details for Girrakool picnic area** (waterfall, easy trek, other nice places in the area), then **other nice places nearby or on the way to/from Hunter Lavender Farm** (little detours okay), then to **remove Broke Village & McNamara Park** (did not like it), and set a style rule: **never use em dash - always use "-"**.
- Rewrote `Girrakool & Hunter Lavender Farm Trip.md`:
  - **Em dashes and en dashes removed** from the file (all "-").
  - **Removed the Broke Village & McNamara Park section** and all references (fuel/food note, detours table, contingencies, image).
  - **Expanded Girrakool section** into a full menu: Girrakool Loop (2 km, Grade 3, 30 min-1 hr; four lookouts; engraving site; cascades; Piles Creek waterfall side trip; safety), Piles Creek Loop (4 km, Grade 5, 2.5-3 hr, partly closed verified), Mooney Mooney Nature Walk (4.2 km one-way, Grade 4), facilities/access, waterfall details.
  - **Added "Nearby & On-the-Way Detours - Little Extras"** with photos, Google Images links, maps, walking details and fit notes:
    - Near Girrakool: **Somersby Falls** (7 min/4.8 km; 800 m return Grade 3; 3 levels; same park fee), **Staples Lookout** (12 min/8.9 km; drive-up), **Bulgandry Art Site** (9 min/7.6 km; 290 m step-free path + boardwalk; Grade 1), **Warrah Lookout/Patonga/Pearl Beach** (37 min/27.2 km; unsealed Warrah Trig Rd is 2WD-accessible per current NPWS visitor info; carpark at end, short Doyles walk to lookout - NOT closed to vehicles as previously thought).
    - Near/on the way to farm: **Krinklewood Estate** (712 Wollombi Rd, Broke; directly on Wollombi -> Broke road, adds ~2 min; open 27 Dec only 10am-5pm; Cezan 11am-2pm; tastings $30 guided / $25-50 self-pour; 10 min from farm), **Baiame Cave** (14 min/14 km from farm; state-significant Baiame painting; dirt track off Welshs Rd, dry weather only; short flat walk; platform; free), **Finchley Cultural Walk/Lookout** (1 km return Grade 3 15-45 min; ~40 min/22.4 km each way from Wollombi; unsealed Yango Creek Rd - bigger detour, not for this schedule).
  - **Two sunset alternatives**: Long Jetty Wharf (west-facing lake jetty, sunset 8:05 pm) and Mount Sugarloaf Lookout (412 m hilltop, ~8:05 pm). Added **Sugarloaf-first combo** timeline: leave farm 4:30 pm -> Sugarloaf ~5:25 pm (55 min/70.5 km) -> 30-40 min -> Long Jetty ~7:00 pm (53 min/72 km) -> sunset 8:05 pm -> home ~10:05 pm (Long Jetty -> SOP 1 hr 29 min/96 km). Combo route from farm ~239 km / ~3 hr 17 min driving (adds ~28 km / ~10-20 min driving vs Long Jetty only).
  - **Maps** (all `avoid=tolls`): updated full route map to **SOP -> Saddles -> Girrakool -> Wollombi -> Lavender -> Mount Sugarloaf -> Long Jetty -> SOP** (verified Google Maps: 5 hr 33 min, 7 destinations in order); added **Sunset combo map (farm -> Sugarloaf -> Long Jetty -> home)** (verified 3 hr 6 min / 237 km); afternoon map now without Broke Village Store; added Girrakool add-ons map (verified). Old hill sunset map and Brooklyn backup kept.
  - **Photos added/verified 200 for every detailed stop and new place:** Saddles (official), Girrakool picnic + loop (NPWS), Wollombi (Commons), Hunter Lavender Farm (official), Long Jetty (Commons), Mount Sugarloaf (Commons), Somersby Falls, Staples, Bulgandry, Warrah (NPWS), Krinklewood (official), Baiame Cave (Singleton Council), Finchley lookout + cultural walk (NPWS). Each heading has a Google Images link and each photo has a source link + Google Images link.
  - Updated sun/light plan with Mount Sugarloaf row and note, shot list, food table, contingencies, practical notes, references and final note.
  - Error fixed: combo driving totals (239 km / 3 hr 17 min; not 334 km / 4 hr 15 min), Mount Sugarloaf-only home leg restored to ~144 km / 1 hr 54 min toll-free, Bulgandry Google Images link fixed, Wikimedia parentheses URLs encoded.
- **Next step:** user to book lavender farm/lunch, decide sunset option (Long Jetty, Mount Sugarloaf, or combo), and confirm 27 Dec holiday hours.

---

## Session 11 - 2026-12-26 (Girrakool planner: cheaper breakfast, dinner in The Entrance, skip far detours)
- User said **Saddles Mount White is too expensive** - find a local cafe with good ratings for breakfast, anywhere on the way. Also asked to **add dinner at The Lakehouse Pizza Bar & Grill or another nice/cheap restaurant in The Entrance or on the way home**.
- User then said **beaches are too far** and to **focus on Girrakool picnic area, Hunter Lavender Farm, Mount Sugarloaf and The Entrance**; **skip additional places - want a relaxed tour**.
- Rewrote `Girrakool & Hunter Lavender Farm Trip.md` as a relaxed core day:
  - **Breakfast:** replaced Saddles with **The Old Road Cafe**, 170 Pacific Hwy, Mount White; (02) 4370 1122; 4.4/722 Google reviews; $1-20; Sunday 7am-5pm; ~53 km / ~55 min from SOP and 12 min / 15.6 km to Girrakool. Backup: **47 Oaks Cafe**, 1109 Peats Ridge Rd, Peats Ridge; 0497 650 281; 4.2/420 reviews; $1-20; Sun 7am-2:30pm; 14 min from Old Road Cafe. Both with verified photos and Google Images links.
  - **Removed all extra detour places:** Somersby Falls, Staples Lookout, Bulgandry Art Site, Warrah/Patonga/Pearl Beach, Krinklewood Estate, Baiame Cave, Finchley Cultural Walk/Lookout, Brooklyn backup, other hill lookouts. Removed their photos, links and references. No beach stops.
  - **Dinner added:** The Lakehouse Pizza Bar & Grill, 27 The Entrance Rd, The Entrance; 0432 307 375; 4.2/743 reviews; $20-40; Sunday 11am-9pm; 4 min / 2.3 km from Long Jetty. Alternatives with photos: The Lakes Hotel (201 The Entrance Rd; (02) 4332 2166; Sun 10am-12am; late pub), The Entrance Social Club (87 The Entrance Rd; (02) 4332 2001; bistro Sun 11:30am-8:30pm), The Greens/Theo's (10 Warrigal St; (02) 4327 3000; 4.5/476; Sun 10am-11pm). Long Jetty options retained (Long Jetty Hotel, The Savoy, Jolly Good Indian).
  - **Maps updated (all avoid=tolls):** Full route now uses The Old Road Cafe; still **Mount Sugarloaf first -> Long Jetty -> home** (verified with 7 destinations; 5h32 in Maps). Added **Dinner map - Long Jetty -> The Lakehouse -> home** (verified 1h23 / 98.9 km) and **Sunset combo + dinner map - Lavender -> Sugarloaf -> Long Jetty -> Lakehouse -> home** (verified ~3h11). Removed add-ons and Brooklyn maps.
  - **Timeline / Food / References / Photography list / Contingencies / Practical notes** rewritten to core relaxed plan; no em dashes or en dashes (all "-").
  - **Images:** 12 images, all verified 200 with source + Google Images links.
- **Next step:** confirm 27 Dec holiday hours for The Old Road Cafe/47 Oaks and The Lakehouse/dinner pick on 26 Dec; book lavender farm, Myrtle & Stone (12:45) and The Lakehouse (6:00-6:10 if pre-sunset).

## Session 11 update - sunset labels
- User clarified order: **Sugarloaf first (A), then Long Jetty (B)**. Swapped planner labels and section order: Section 6 is now **Sunset Alternative A - Mount Sugarloaf Lookout**; Section 7 is **Sunset Alternative B - Long Jetty Wharf**. Updated TOC, loop summary, sun/light table, timeline Option B, Core Stops table, photo shot list and final note to match A then B.

## Session 11 update - home address
- User set start/end (home) to **7 Australia Avenue, Sydney Olympic Park NSW 2127**. Updated header, route, loop times, all Google Maps origin/destination links, driving legs, sun/light table, timeline, sections and references to use 7 Australia Ave. Map link verified resolving to "Home (7 Australia Ave)".

---

## Session 12 - 2026-12-28 (New Kangaroo Valley one-day trip for Wed 30 Dec 2026)
- User asked for a **new 1-day Kangaroo Valley trip on Wed 30 Dec 2026**, start/end **7 Australia Ave, Sydney Olympic Park**, depart 0800, return at night, visit Kangaroo Valley + nearby places, suggest cheap/good breakfast and lunch on the way, only 4-5 top places, relaxed trip, create new md file.
- Created **`Kangaroo Valley Day Trip.md`** with 5 top places only:
  1. **Mannings Lookout** (NPWS, off Mannings Lookout Rd; 100 m each way, 10-15 min, easy, fenced lookout; unsealed 2WD; parking at end; views over Kangaroo Valley/Morton NP/Budderoo NP).
  2. **Hampden Bridge + Kangaroo Valley village** (77 m timber-decked suspension bridge opened 1898; pedestrian footway; park near bridge/village; flat walk across bridge 5-10 min return).
  3. **The Lookout Cambewarra Mountain** (182 Cambewarra Lookout Rd, Beaumont NSW 2577; weekdays 10am-3pm, weekends 9am-3pm; 4.6/1,974 reviews; $20-40; casual lunch with Shoalhaven view; drive-up parking).
  4. **Red Rocks Trig walking track** (1 km return, Grade 3, 20-40 min; Leebold Hill Rd 5 km then Red Rocks trig trail 500 m; unsealed/boggy after rain; parking at intersections; no water/toilets; views over Kangaroo Valley/Morton NP).
  5. **Bendeela Recreation Area** (Bendeela Rd; open 24h; free day use; Kangaroo River, wombats at dawn/dusk; stay 5 m away; no pets/fires/drones; toilets + drinking water; camping booked out 27-30 Dec but day visits fine; **Tallowa Dam closed until mid-2027**).
- **Breakfast on the way:** primary **The Highlands Classic Cafe**, 6A Bowral Rd, Mittagong NSW 2575; 0477 669 679; Mon-Fri 6am-3pm, Sat-Sun 7am-3pm; 4.5/96 reviews; cheap menu - bacon & egg roll $12, BAE $12, toasties $9, big breakfast $25; backup **Station Coffee House**, 12 Bowral Rd, Mittagong; (02) 4871 1171; 4.5/~850 reviews; 6am-4pm weekdays; mains ~$29-30.
- **Lunch options:** primary **The Lookout Cambewarra Mountain** (view lunch); village alternatives **Maddison's In The Valley** (158 Moss Vale Rd; 0436 443 618; Mon-Thu 6:30am-3pm, Fri-Sun 6:30am-4pm; 4.5/470; $20-40), **The Friendly Inn Hotel** (159 Moss Vale Rd; (02) 4465 1355; hotel 11am-10pm, bistro lunch 11:30-3pm; 4.2/1,719), **Valley Bliss Eatery** (Shop 2/146 Moss Vale Rd; (02) 4465 2949; Tue-Sun 8am-2pm; 4.8/102).
- **Maps:** overall route (7 stops, ~340 km / 5h15 driving, verified 5h15 in Maps), morning map (Home -> breakfast -> Mannings -> Hampden, verified 2h07/147 km), afternoon map (Hampden -> The Lookout -> Red Rocks -> Bendeela -> Home, verified 3h11). All `avoid=tolls`.
- **Images:** 12 images all verified 200, each with Google Images heading link and source link. No em dashes/en dashes; all '-'.
- **Timeline:** depart 8:00; breakfast 9:15-10:00; Mannings 10:45-11:20; Hampden/village 11:40-12:25; lunch The Lookout 12:45-1:45; Red Rocks 2:00-2:45; Bendeela 3:20-7:15; home ~9:30 pm. Optional stay for sunset ~8:09 and leave ~8:20, home ~10:35.
- **Note:** new file is independent of `Southern Highlands Trip.md`; user may want to choose one for 30 Dec.

## Session 12 update - Kangaroo Valley Day Trip photos + optional notes
- User reported place photos were broken and asked to fix + add relevant photos. Also shared notes on Bendeela (wombats/kangaroos/river sunset), Kangaroo Valley Golf Course no-through road kangaroos at sunset, Drawing Room Rocks (3 km return, 25 min from KV), kayaking.
- **Fixed photos:** downloaded all 12 old external photos and saved optimized local JPEGs in `images/kangaroo-valley/` (16 files, ~1.4 MB). Replaced all `<img src>` remote URLs in `Kangaroo Valley Day Trip.md` with relative local paths. Added extra photos: Kangaroo Valley village, golf course, Drawing Room Rocks, kayak.
- **Bendeela section expanded:** wombats begin emerging ~1 hr before sunset; park at second toilet block and walk down little hill to burrows, greatest concentration toward end of campground; kangaroos common on grass/river flats late afternoon; river catches warm light towards sunset.
- **Added `Optional Extras From Your Notes` section** (not in main 5-stop plan):
  - **Kangaroo Valley Golf Course** (391 Mount Scanzi Rd; from Hampden Bridge follow Mount Scanzi Rd 3-4 km; sharp left before entrance onto quiet no-through road that loops above course; drive slowly/stay in car; huge kangaroo mobs, best early morning/sunset; optional 15-25 min).
  - **Drawing Room Rocks** (Woodhill Mountain Rd, Brogers Creek/Berry area; ~25 min from KV; 3 km return, 188 m climb, 1-1.5 hr; steep/rough; unfenced cliffs; parking only ~2 cars at trailhead; excellent sunset/sunrise; best as swap for Red Rocks or separate day).
  - **Kayak on Kangaroo River** (Kangaroo Valley Kayaks at Hampden Bridge, 0428 999 426; Hampden Bridge -> Bendeela 5 km one-way, min 2.5 hr, double $150 / single $75, 1.5 km small rapids, competent swimmers, 8+; flat-water Bendeela paddle min 2 hr, double $150/single $75/family canoe $150, novices/kids 5+, competent swimmers; Kangaroo Valley Safaris 2031 Moss Vale Rd, 7 days 8am-5pm, 02 4465 1502).
  - Optional extras have photos, Google Images links and Google Maps links; main plan remains 5 stops, home ~9:30 pm.
- All photos local; no remote img tags; no em/en dashes.

---

## Session 13 - 2026-12-31 (Created canonical preferences file)
- User asked to create/update all recurring preferences in a **single file** so they don't need to repeat them.
- Created **`PREFERENCES.md`** as the single source of truth covering: travellers/home address, relaxed photography-first trip style, places scope (4-5 top places, optional extras marked), cheap/good food preferences, maps (`avoid=tolls`, start/end 7 Australia Ave), place detail format, free/low-cost parking, local photos + Google Images heading links, no em/en dashes, markdown format, commits/pushes and update to new repo URL `git@github.com:ujjaldey/Sydney-Trips.git`.
- Also note: repo remote updated to `git@github.com:ujjaldey/Sydney-Trips.git` after GitHub rename.

---

## Session 14 - 2026-12-31 (Cronulla & Kurnell Day Trip for Fri 1 Jan 2027)
- Created **`Cronulla & Kurnell Day Trip.md`** per `PREFERENCES.md`: 8:00 am start, home by ~2:50 pm (6 hr 50 min), photography-first, 5 stops, no tolls, under 100 km.
- **Route / driving (Google Maps, avoid=tolls):** 7 Australia Ave -> Cronulla Park (29.9 km, 46 min) -> Darook Park (1.8 km, 4 min) -> Hungry Point Reserve (1.1 km, 3 min) -> Cape Solander (14.9 km, 22 min) -> home (39.0 km, 53 min). **Total ~87 km / ~2 hr 10 min.**
- **Timeline:** 8:45-9:25 Cronulla Beach; 9:30-10:20 Darook Park (coffee + sandwiches, best relaxed spot); 10:25-11:10 Hungry Point Cliff Top Walk; 11:35-11:55 Cape Solander; 11:55-2:00 Cape Baily Lighthouse return (~6 km, 2 hr); home ~2:50.
- **Parking findings (as of Dec 2026):**
  - Cronulla Park car park: 117 spaces, free, 2-hour limit (max 4 hr) during restricted periods. Backup: Croydon Street car park, 474 spaces, 2/4 hr spaces (roof 4 hr), 5-10 min walk. North Cronulla beachfront 3 hr on weekends/public holidays. Residents' permit zones apply in some streets.
  - Darook Park: no dedicated car park; free residential street parking on Darook Park Rd / Nicholson Pde; fills early.
  - Hungry Point Reserve car park: 32 spaces, free, 4 hr limit; gate auto-locks each evening (summer ~8 pm, check sign).
  - Cape Solander / Cape Baily: Kamay Botany Bay NP Kurnell area entry **$8 per vehicle per day**, covers both stops same day; coin/card machine or Park'nPay; park open 7 am-7:30 pm.
- **Place details:** Darook Park has bubbler, toilet + MLAK toilet, no dogs on beach, stingrays in shallows, no fuel-fired BBQs. Hungry Point Cliff Top Walk ~500 m one way / 1 km return, 45 min, elevated suspended boardwalk, accessible viewing deck, seats/picnic table, no toilet on site. Cape Baily track 8 km return full (3 hr, Grade 2), lighthouse ~3 km one way from Cape Solander; no water/shade/toilets on track.
- **Honest verdicts:** Voodoo Point = skip (advanced shore dive/surf break, rugged rock shelf, dangerous entry, unpatrolled, no facilities). Mushroom Rock = skip (off-track social-media rock feature, no formed track, fragile cliffs). Skylight Cave = closed by NPWS, do not enter.
- **Photos:** saved 11 optimized local JPEGs in `images/cronulla-kurnell/` (Wikimedia Cronulla + Cape Baily Lighthouse; Sutherland Shire Council Darook Park + Hungry Point; NSW NPWS Cape Solander + Cape Baily track; Cronulla Life Darook Beach). All referenced with relative paths and credited. No em/en dashes.

---

## Session 15 - 2026-12-31 (Added Voodoo Point, Mushroom Rock and Potter Point to Cronulla/Kurnell plan)
- User liked Voodoo Point and Mushroom Rock and asked to add them, then asked about adding Potter Point too and whether they can be visited by car.
- **Access answer:**
  - **Voodoo Point: yes by car.** Free car park at the end of **Sir Joseph Banks Drive** off Captain Cook Drive (Voodoo Point car park, approx -34.0397, 151.2116). Small/limited spaces; no NPWS entry fee for the Potter Point section; park hours 7 am-7:30 pm; no facilities/toilets/water. Google Maps: "Voodoo Point, Diving".
  - **Mushroom Rock: not by car.** No car park. Nearest car park is the same **Voodoo Point car park** - about **600 m / 8 min walk** along the clifftop/rock platform. Plus code X669+73, approx -34.0393, 151.2177.
  - **Potter Point: add it.** It is on the same walk, about **220 m / 3 min** from Voodoo Point car park (plus code X657+GP, approx -34.0412, 151.2143).
  - **Cape Baily Lighthouse** is about **1.5 km / 22 min** from Voodoo Point car park via the Cape Baily Track, or **900 m / 14 min** from Mushroom Rock. Full loop Voodoo Point -> Potter Point -> Mushroom Rock -> Lighthouse -> Voodoo Point = **~3.0 km, ~45 min walking**, mostly flat; allow 1 hr 15 with photos.
- **Updated plan:** 8:00 am start; home ~2:15 pm (6 hr 15 min); total drive **~91 km / ~2 hr 13 min** with Voodoo Point waypoint (Google Maps, avoid=tolls, still under 100 km).
- **New order:** Cronulla Beach -> Darook Park (coffee/sandwiches) -> Hungry Point -> Voodoo Point car park -> walk Voodoo/Potter/Mushroom/Cape Baily -> Cape Solander -> home. Voodoo Point car park replaces long 6 km Cape Solander lighthouse walk, so day stays 6-7 hours.
- **Tide/safety:** 1 Jan Kurnell low tide **10:33 am** (0.6 m), high **4:15 pm** (1.18 m). Plan visits the rock platform ~11:30 am-12:45 pm (about 1 hr after low). Warn: exposed reef break, fast-moving water, sharp rocks; no swimming/wading; skip Mushroom Rock if swell up; return on higher Cape Baily Track; Skylight Cave remains closed.
- **Docs/photos updated:** Top 6 places now include Voodoo Point, Potter Point & Mushroom Rock. Removed old "skip" verdicts. Added 3 local photos in `images/cronulla-kurnell/`: `voodoo_point.jpg` (Google Maps - Voodoo Point, Michael Begg), `potter_point.jpg` (Wikimedia Commons, Maurice van Creij CC BY 3.0), `mushroom_rock.jpg` (Google Maps - Mushroom Rock, Xiao Zhuo Wen). Added walking loop map, place links, credits, references, tide details, photography and safety notes.

---

## Session 16 - 2027-01-01 (Kangaroo Valley retargeted to Sat 2 Jan 2027, shortened)
- User asked to go back to the Kangaroo Valley day trip for **Saturday 2 January 2027**, starting **8:00 am** from 7 Australia Ave, can return any time at night, comfortable under 400 km (no hard limit).
- **Updated `Kangaroo Valley Day Trip.md`** (same file, retargeted): title/date to Sat 2 Jan 2027; Saturday weekend hours noted; default plan now stays for **sunset ~8:10 pm** and dusk wombats at Bendeela, leaves ~8:30 pm, home ~10:45 pm. Driving ~340 km / ~5 hr 15 min (under 400 km), toll-free.
- **Shortened the planner** from 435 lines to ~260 lines: removed the hour-by-hour timeline entirely; compressed Know Before You Go, Sun & Light (no full day table), Maps, Top 5 places, optional extras, food, practical notes and references. Kept all 5 top places, photos, maps, breakfast/lunch options, optional extras and photo credits.
- **2 Jan 2027 details:** sunrise ~5:48 am, sunset ~8:10 pm, civil twilight ~8:38 pm. Forecast ~19-26°C, partly cloudy, small shower chance, UV extreme. Saturday hours: Highlands Classic Cafe 7am-3pm; The Lookout 9am-3pm; Maddison's 6:30am-4pm; Valley Bliss 8am-2pm.
- **Reminders:** Tallowa Dam still closed until mid-2027; Bendeela day use free/open 24h, no booking; check NPWS alerts for Mannings/Red Rocks and BOM before leaving.
- Reused existing local photos in `images/kangaroo-valley/`; no em/en dashes.

---

## Session 17 - 2027-01-01 (Kangaroo Valley refocused on 3 musts + sunset plan)
- User asked to avoid too many places, move extras to optional, keep a relaxed trip; must-see: **Bendeela Recreation Area, Kangaroo Valley Golf Course towards sunset, Drawing Room Rocks**. Asked which is best for sunset and to plan accordingly.
- **Sunset verdict:** **Drawing Room Rocks is the best for the actual sunset** (west-facing unfenced clifftop over the Shoalhaven). Golf Course is best for kangaroos in late afternoon (5:00-6:15 pm), not the actual sunset. Bendeela is the relaxed daytime river stop (12:45-4:45 pm); staying for Drawing Room Rocks sunset means no Bendeela dusk wombats. Alternative noted: swap to Bendeela dusk if wombats are preferred.
- **New main plan:** 8:00 home -> The Highlands Classic Cafe breakfast (~9:20-10:10) -> The Friendly Inn Hotel lunch (11:30-12:30) -> Bendeela 12:45-4:45 -> Golf Course kangaroos 5:00-6:15 -> Drawing Room Rocks trailhead ~6:55, sunset ~8:10, descend with headtorch -> home ~10:45-11:00 pm.
- **Driving:** overall route Home -> Highlands -> Friendly Inn -> Bendeela -> Golf -> Drawing Room Rocks -> Home = **~345 km / ~4 hr 59 min** (Google Maps, avoid=tolls). Legs: 100 km/1h18; 45.2 km/44m; 8.8 km/12m; 12 km/15m; 32.2 km/41m; 147 km/1h52. Under 400 km.
- **Sun 2 Jan:** sunrise ~5:48 am, sunset ~8:10 pm, civil twilight ~8:38 pm. Forecast ~19-26C, partly cloudy, small shower chance, UV extreme.
- **Refocused `Kangaroo Valley Day Trip.md`** (~210 lines, down from 264): only 3 main places with photos; optional table now contains Mannings Lookout, Hampden Bridge/village, The Lookout Cambewarra, Red Rocks Trig and kayaking. Kept breakfast/lunch with photos, compact sunset plan, practical notes and credits. No hour-by-hour table.

---

## Session 18 - 2027-01-01 (Added Mannings Lookout + Hampden Bridge back to main Kangaroo Valley plan)
- User said removing all good places left only 3, not justified for a full day; asked to add some good places back on the trip, update the map, and give details/description/best photo/Google Images link for each.
- **Main plan now has 5 places:** Mannings Lookout (10:37-11:12), Hampden Bridge & village (11:30-11:50), Bendeela (1:00-4:45), Kangaroo Valley Golf Course (5:00-6:15), Drawing Room Rocks sunset (~8:10). Must-sees Bendeela, Golf and Drawing Room Rocks retained; Mannings + Hampden are the two easy classics added back.
- **Updated overall route:** Home -> Highlands Cafe -> Mannings Lookout -> Hampden Bridge -> Friendly Inn lunch -> Bendeela -> Golf Course -> Drawing Room Rocks -> Home = **~350 km / ~5 hr 08-10 min** (Google Maps, avoid=tolls). Morning and afternoon maps updated. Legs: 100km/1h18; 32.5km/32m; 14.9km/18m; 1.7km/2m; 8.8km/12m; 12km/15m; 32.2km/41m; 147km/1h52.
- **Optional places still have full details, best photos and Google Images links:** The Lookout Cambewarra Mountain (lunch-with-view alternative), Red Rocks Trig (1km return walk), kayaking. They are not on the main driving map.
- **Timing:** 8:00 depart; breakfast 9:20-10:05; Mannings 10:37-11:12; Hampden 11:30-11:50; lunch 12:00-12:50; Bendeela 1:00-4:45; Golf 5:00-6:15; Drawing Room trailhead ~6:55; sunset 8:10; home ~10:45-11:00.
- All main and optional places have photos, descriptions, maps and Google Images links. `Kangaroo Valley Day Trip.md` is ~281 lines. Commit to follow.

---

## Session 19 - 2027-01-01 (Kangaroo Valley timing for kangaroos, sunset and wombats + dinner + petrol + 2 maps)
- User asked to time the day for the right places at the right time: kangaroos, sunset, and "that other animal" (wombats). Also asked for a decent cheap dinner (not unhealthy fast food), a petrol pump just before arriving home at night, and exactly two maps: one route with major options and one with all options.
- **Final timed plan:**
  - 8:00 depart; 9:20-10:05 breakfast The Highlands Classic Cafe; 10:37-11:12 Mannings Lookout; 11:30-11:50 Hampden Bridge; 12:00-12:50 lunch The Friendly Inn; 1:00-4:15 Bendeela (day, relaxed); 4:30-5:40 golf course kangaroos; 5:40-6:11 drive to Berry; 6:15-6:55 early dinner Berry Thai; 6:55-7:05 drive to Drawing Room Rocks; 7:05-7:50 climb; 8:10 sunset; 8:15-8:50 descend; 8:50-9:37 drive to Bendeela; 9:35-10:20 wombats after dark; 10:20-12:20 drive to Shell; 12:20-12:30 refuel; 12:35-12:40 home.
- **Sunset verdict:** Drawing Room Rocks is best for actual sunset; golf course is late-afternoon kangaroos (4:30-5:40); Bendeela is visited twice: daytime relax + after-dark wombats (wombats nocturnal). Fallback: Bendeela dusk 7:00-8:10 pm if skipping Drawing Room sunset, home ~10:15-10:30.
- **Dinner:** Berry Thai Restaurant, 6/97 Queen St, Berry, (02) 4425 1006, open 7 days dinner 5-9pm, 4.6 stars (442 reviews), $20-40; 10 min from Drawing Room Rocks trailhead. Healthy picks: satay, Tom Yum, veg/curry with steamed rice; ask mild/less oil, skip deep-fried. Backup INDIKA House of Tandoor, Shop 2/89 Queen St, Berry. Downloaded local photo `images/kangaroo-valley/berry-thai.jpg` from official website.
- **Petrol before home:** Shell Reddy Express Lidcombe, 18 Parramatta Rd, Lidcombe NSW 2141, (02) 9166 4614, open 24 hours, ~1.5 km / 4 min from home. Backup Metro Petroleum, 134 John St, Lidcombe (24h, ~2.5 km). Bendeela -> Shell ~150 km / 2 hr 02 min.
- **Two maps created in plan:**
  - **Map 1 - route with major options (recommended timed plan):** Highlands, Mannings, Hampden, Bendeela, Golf, Berry Thai, Drawing, Bendeela, Shell, home. Google Maps ~385 km / ~6 hr 06 min, under 400.
  - **Map 2 - route with all options:** adds The Lookout Cambewarra + Red Rocks Trig, omits Friendly Inn/Hampden? No: route = Mannings, Hampden, The Lookout, Red Rocks, Bendeela, Golf, Berry Thai, Drawing, Bendeela, destination Shell. 419 km to Shell + 1.5 km home = ~421 km / ~6 hr 57 min; over 400 comfort target, bigger/tighter day. Breakfast at Highlands on the way before Mannings.
- File updated to ~316 lines with Berry Thai dinner section and Shell petrol section, updated credits/references and final note. No em/en dashes. Commit to follow.

---

## Session 20 - 2027-01-01 (Kayak added as must-go; Mannings dropped)
- User asked if adding **Kayak on the Kangaroo River** to must-go is too much, and which places can be dropped.
- **Verdict:** Yes, it is too much with the previous plan; best drop **Mannings Lookout** and the separate Hampden Bridge village walk. Keep Hampden Bridge as a quick photo/kayak launch stop (Kangaroo Valley Kayaks office is at Hampden Bridge). That makes the kayak fit without cutting sunrise/sunset/wildlife.
- **Kayak choice:** Book **Kangaroo Valley Kayaks**, Hampden Bridge office, 0428 999 426. Main option: **Hampden Bridge -> Bendeela one-way adventure**, min 2.5 hr including minibus back to Hampden; 5 km, 1.5 km small rapids; double $150, single $75; competent swimmers, children 8+. Calmer option: Bendeela/Lake Yarrunga flat-water paddle, min 2 hr, $75 single / $150 double, novices/kids 5+. Book first slot after 11:00; check river conditions.
- **New main schedule:** 8:00 depart; 9:20-10:05 breakfast; 10:50-11:15 Hampden Bridge + kayak check-in; 11:15-1:45 kayak; 2:00-2:45 late lunch The Friendly Inn; 2:57-4:15 Bendeela short relax; 4:30-5:40 golf course kangaroos; 6:15-6:55 Berry Thai dinner; 7:05 Drawing Room Rocks trailhead; 8:10 sunset; 9:35-10:20 Bendeela wombats; 12:20-12:30 Shell petrol; home ~12:35-12:40 am.
- **Maps:** Map 1 major route updated to include kayak/Hampden and exclude Mannings: **~384 km / ~6 hr 01 min**, under 400. Map 2 all-options kept but marked reference only: includes Mannings, The Lookout, Red Rocks; ~421 km / ~7 hr plus no time for kayak - too much for one day.
- **File edits:** Main places now 4 + kayak (Hampden Bridge & Kayak, Bendeela, Golf, Drawing). Mannings moved to optional with photo/description/Google Images. Kayak moved from optional into Hampden Bridge section with photos/booking info. Updated timings, photography, practical notes, credits, final note. ~299 lines. No em/en dashes. Commit to follow.

---

## Session 21 - 2027-01-01 (Final Kangaroo Valley plan: Mannings back, kayak must-go, no dinner, petrol only before home)
- User then asked: add Mannings back, remove Hampden Bridge village walk; then "we have dinner after 1900 or 2000"; then "ok.. ignore dinner"; then "just return from the final destination to home stopping at nearby petrol pump".
- **Final decision:** No dinner stop. After Drawing Room Rocks sunset, the final destination is **Bendeela Recreation Area after dark (~9:37-10:20 pm) for wombats**, then return home with a petrol stop at **Shell Reddy Express Lidcombe** (18 Parramatta Rd, 24h, 1.5 km from home, ~12:20-12:30 am), home **~12:35-12:40 am**.
- **Main plan:** 8:00 home; 9:20-10:00 breakfast Highlands; 10:32-10:55 Mannings Lookout (back in); 11:13-11:30 Hampden Bridge quick photo + kayak check-in; 11:30-2:00 kayak Hampden Bridge -> Bendeela one-way (book Kangaroo Valley Kayaks 0428 999 426); 2:05-2:50 late lunch Friendly Inn; 3:02-5:00 Bendeela river relax; 5:15-6:30 golf course kangaroos; 7:11 Drawing Room Rocks trailhead; 8:10 sunset; 8:50 descend; 9:37-10:20 Bendeela wombats; 10:20-12:20 drive to Shell; 12:20-12:30 fuel; 12:35-12:40 home.
- **Dropped:** Hampden Bridge village walk (Hampden Bridge only quick photo/kayak launch); no dinner (The Rutledge/Berry Thai removed from plan). Mannings is back in main. All options map = Mannings, Hampden, The Lookout, Red Rocks, Bendeela, Golf, Drawing, Bendeela -> Shell = ~421 km / ~6h56; reference only, too much with kayak.
- **Maps:** Map 1 major route = Highlands -> Mannings -> Hampden(kayak) -> Bendeela -> Golf -> Drawing -> Bendeela -> Shell -> home = **385 km / 6h05**, under 400 km. Map 2 all options = 419 km to Shell +1.5 km home = 421 km / 6h56.
- **File cleanup:** removed Berry Thai and The Rutledge images; file ~296 lines. No em/en dashes. Commit to follow.

---

## Session 22 - 2027-01-01 (Bendeela kept for sunset; Drawing Room Rocks before it)
- User: "ok keep it for sunset. then visit drawing room before or after it?"
- **Decision:** **Drawing Room Rocks before Bendeela**, in the late afternoon, because after the 8:10 pm sunset the clifftop walk is dark/unfenced and Bendeela is the sunset/wombat spot. New order: Home -> Highlands breakfast -> Mannings -> Hampden Bridge/kayak -> Friendly Inn late lunch -> **Drawing Room Rocks (late afternoon)** -> Golf Course kangaroos -> **Bendeela sunset + wombats (final stop)** -> Shell -> Home. No separate daytime Bendeela relax; kayak ends at Bendeela and evening visit covers sunset/wombats.
- **Timings:** 8:00 depart; 9:18-9:50 breakfast; 10:22-10:45 Mannings; 11:03-11:15 Hampden check-in; 11:15-1:45 kayak; 1:50-2:35 late lunch; 3:15-5:05 Drawing Room Rocks; 5:45-6:50 golf kangaroos; 7:05-8:45 Bendeela sunset (8:10) + wombats; 8:45-10:47 drive to Shell; 10:47-10:57 refuel; home ~11:00-11:10 pm.
- **Maps updated:** Map 1 major route = Highlands, Mannings, Hampden, Friendly, Drawing, Golf, Bendeela, Shell -> home = **370 km / 5 hr 45 min** (under 400). Map 2 all options = Mannings, Hampden, The Lookout, Red Rocks, Drawing, Golf, Bendeela -> Shell = 395 km to Shell +1.5 home = 396.5 km / 6h17; reference only, too much with kayak.
- Practical notes/photography/final note updated: Drawing Room afternoon, Bendeela sunset+wombats 7:05-8:45, home ~11 pm, no dinner, Shell 24h. File ~294 lines, no em/en dashes.
