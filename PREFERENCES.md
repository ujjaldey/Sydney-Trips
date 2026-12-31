# Trip Planning Preferences - Ujjal & wife

> **Use this file as the single source of truth for every new trip plan.** Read it before planning and apply it without asking again. If a new instruction conflicts with it, the latest instruction wins for that trip, and then update this file.

## Travellers & home
- **Travellers:** Ujjal & wife - both photographers.
- **Home / start / end for every trip:** **7 Australia Ave, Sydney Olympic Park NSW 2127**.
- Unless stated otherwise, day trips start from home and finish at home.
- Default departure for day trips: **8:00 am**, unless another time is given.
- Day trips should return in the evening or at night (approx. 6-7 hours or a relaxed full day, unless specified).

## Trip style
- **Relaxed, no rush.** Avoid over-packed itineraries.
- **Photography first:** landscape, people and street. Strong scenic viewpoints, good light and interesting character.
- **Nature first:** hills, escarpment, farmland, rivers, lakes, coast, rock formations and open views.
- **Avoid been-there / touristy places** where possible.
- **Avoid:** gardens, forest/rainforest walks, adventure sports, memorials, historic sites and museums - unless the user specifically asks for one.
- **No long detours** just to add a place. Focus on the requested area.
- Day trips should have **only 4-5 top places** unless asked for more. Put anything extra in a clearly marked **optional** section and explain the time cost honestly.
- If a place is not really worth it, say so and leave it out or mark it as optional with a reason.
- Casual wine/cheese tasting is welcome.
- Keep drive time sensible: normally up to ~4 hours from Sydney for a longer day or overnight trip; short local trips should stay within the requested limit (e.g. 100 km total if given).
- Always give opening hours / holiday-hours caveats and say to check ahead. Note seasonal closures and known track/road closures.

## Food & drink
- **Cheap, good food and good ambience - no luxury.**
- Suggest **breakfast and lunch on the way**, plus dinner where relevant.
- Prefer casual cafes, bakeries, pubs, clubs, local takeaway and cheap local spots with good ratings.
- Include approximate price range, opening hours, address, phone and a booking note where useful.
- If the user brings sandwiches/coffee from home, suggest a **scenic place to sit and relax** (picnic tables, lawn, lookout, toilets nearby if possible).
- Wine/cheese stops are fine when relaxed and casual.

## Maps & navigation
- **All Google Maps links must use `avoid=tolls`** unless the user says otherwise.
- Every trip needs:
  - **Overall route map** starting and ending at **7 Australia Ave, Sydney Olympic Park NSW 2127**.
  - **Day map(s)** for each day.
  - **Place links** for individual stops.
- Waypoints must resolve in Google Maps. Use exact business/place names with address or coordinates if a name is ambiguous.
- Show maps as **tidy markdown hyperlinks** - never raw URLs.
- Verify the route/resolved waypoints where possible and note approximate total km and drive time.
- Include driving legs (distance + driving time) and overall driving total.
- For multi-day trips, include a day-by-day itinerary table.

## Places & details format
For each place include:
- **Name** with a heading link to **Google Images** for that exact place.
- Good, relevant photo(s) - a photo that actually describes the place, not a random generic image.
- **Address / Google Maps link** (and official/NPWS/council link where available).
- **What it is and why it is worth visiting.**
- **Best time / light / photo style.**
- **Walking details:** distance, time, grade/difficulty, track notes.
- **Parking:** where to park, cost, time limits, gate closing times, free/low-cost alternatives preferred.
- **Facilities:** toilets, water, shade, food, accessibility.
- **Verdict:** must-go / optional / skip (with reason).

## Parking
- **Identify nearby parking spots for every stop.**
- Prefer **free or low-cost parking** and mention paid-only options clearly.
- Note street parking restrictions, permit zones, time limits, gate closing times, busy periods and overflow options.
- For national parks note entry fees per vehicle per day and whether one fee covers multiple stops in the same park on the same day.
- For popular beaches/lookouts on holidays, suggest arriving early or using quieter nearby streets - while respecting residents.

## Photos & images
- **Save photos locally in the repo** under `images/<trip-slug>/` and reference them with **relative local paths** so they never break. Do not rely on hotlinked external images.
- Only use a photo that clearly describes the actual place. Verify the image loads/opens before including it.
- Credit the source and link to the source page/file.
- Every place heading must have a **Google Images search link** for that place.
- Include additional relevant photos where helpful (e.g. food, lookout, beach, wildlife), not filler.

## Writing style & format
- Markdown files in this folder, one file per trip, e.g. `Cronulla & Kurnell Day Trip.md`.
- **Never use em dashes or en dashes.** Always use `-` (hyphen).
- Use tidy headings, tables, bullet points and short paragraphs.
- Include a **Table of Contents**.
- Usual sections: summary/status, Know Before You Go, Maps (overall + each day), Sun & Light Plan (sunrise/sunset for the date), Hour-by-Hour Timeline, Places in Detail, food/picnic options, optional extras if any, photography opportunities/shot list, practical notes & packing, references & image sources.
- Include sunrise/sunset times, UV/heat reminders, safety warnings, tide/swell warnings where relevant, and phone-signal notes for remote areas.
- End with a clear final note and a suggested order/verdict.
- For overnight trips: hotel/base details, address, phone, check-in/out, nights, facilities, booking status.
- Commit and push every change to the repo after completing it, with a clear commit message. Update `memory.md` with what changed.
- Git repo: `https://github.com/ujjaldey/Sydney-Trips` (SSH remote: `git@github.com:ujjaldey/Sydney-Trips.git`).

## Quick checklist for every new plan
1. Date, departure time, start/end at 7 Australia Ave, total drive and return time.
2. 4-5 top places only, relaxed pace, photography-first.
3. Breakfast/lunch/dinner options: cheap, good, good ambience.
4. Scenic sit-and-relax spot for sandwiches/coffee if requested.
5. Overall + day Google Maps links with `avoid=tolls`.
6. Google Images link + good local photo for every place.
7. Walking details and free/low-cost parking for every place.
8. Honest verdict on optional/unworthy places.
9. No em dashes; all hyphens.
10. Commit, push and update memory.
