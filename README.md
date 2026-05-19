# Festival Schedule (Pebble)

Embedded festival schedule for Pebble watches (Emery + Diorite). Browse sets by time, day, and stage; save favorites; push timeline pins from the phone.

This repo is structured so you can swap in another festival’s data without rewriting the UI.

If you use this for a festival app, I just ask that you credit Eric Lindholm's Festival Schedule. Have fun, and Happy Roo.

## Quick start (new festival)

1. Edit schedule data in `scripts/generate_schedule.py` (see [Schedule import format](#schedule-import-format)).
2. Run `python scripts/generate_schedule.py` to regenerate `src/schedule.c`.
3. Update festival calendar constants in `src/schedule_time.c`.
4. Adjust stage/day counts in `src/schedule.h` if needed.
5. Rebrand `package.json`, root menu title in `src/app.c`, timeline pin prefix in `src/schedule_format.c`, and defaults in `src/js/app.js`.
6. Optionally remap stage highlight colors in `src/app.c` (`stage_highlight_background`).
7. Build with the Pebble SDK / CloudPebble and enable Timeline on the [Rebble Developer Portal](https://dev-portal.rebble.io/).

---

## Schedule import format

The canonical source for the embedded schedule is the `SHOWS` list in `scripts/generate_schedule.py`. Each entry is one performance:

```python
# (artist, day, stage, start_h, start_m, end_h, end_m)
("Artist Name", 0, 1, 18, 45, 19, 45),
```

| Field | Type | Description |
|-------|------|-------------|
| `artist` | string | Display name (keep under ~31 characters for menu rows). |
| `day` | int | **Calendar day index** for the festival weekend (see [Day index](#day-index)). |
| `stage` | int | **Stage index** `0` … `N-1` (see [Stages](#stages)). |
| `start_h`, `start_m` | int | Start time, 24-hour clock (e.g. `23`, `0` = 11:00 PM). |
| `end_h`, `end_m` | int | End time, same format. |

### Rules

- **Order does not matter** — the app sorts by time when displaying lists.
- **Overnight sets** — If end clock is earlier than start clock on the same calendar day, the generator treats the set as ending the next morning (adds 24 hours). Example: `23, 0` → `1, 0` is 11:00 PM–1:00 AM.
- **After-midnight times** — Times from midnight until **6:00 AM** belong to the **previous festival day** (see `SCHEDULE_LATE_NIGHT_CUTOFF` in `src/schedule.h`). On import, still use the **calendar** `day` index for that date; the script and runtime adjust festival-day grouping.
- **Duplicates** — Each row should be a unique performance. Timeline pins use `show_index`; duplicates are not supported.
- **Maximum shows** — Practical limit is ~200–300 sets (RAM and menu rebuild time). The generator and menus are tested around ~100 sets.

### Example block

```python
SHOWS = [
    ("Headliner A", 0, 0, 20, 0, 21, 30),   # Thu, What Stage, 8:00p–9:30p
    ("Headliner B", 1, 0, 22, 0, 23, 30),   # Fri
    ("Late Night DJ", 1, 2, 1, 0, 3, 0),   # Sat 1:00a–3:00a (festival Fri night)
]
```

---

## Stages

Edit both lists in `scripts/generate_schedule.py`; indices must match `stage` in every show row.

```python
STAGES = ["What Stage", "Which Stage", "The Other", "This Tent", "That Tent"]
STAGE_SHORT = ["What", "Which", "Other", "This", "That"]
```

| Index | Bonnaroo 2026 (example) |
|-------|-------------------------|
| 0 | What Stage |
| 1 | Which Stage |
| 2 | The Other |
| 3 | This Tent |
| 4 | That Tent |

If you add or remove stages:

1. Change `STAGES` / `STAGE_SHORT` (same length).
2. Set `NUM_SCHEDULE_STAGES` in `src/schedule.h` to that length.
3. Update `stage_highlight_background()` in `src/app.c` (Emery colors, one `case` per stage).

Short names appear in menus and on Show Details (`What - 12:30p-2:00p`). Full names are used for timeline pins and some subtitles.

---

## Day index

Festival days are **6:00 AM → 6:00 AM** (not midnight). The app labels them **Day 0**, **Day 1**, … in Pinned Shows section headers.

In `generate_schedule.py`:

```python
DAYS = ["Thu Jun 11", "Fri Jun 12", "Sat Jun 13", "Sun Jun 14"]
DAY_OFFSET = [11, 12, 13, 14]  # calendar day-of-month for each festival day index
```

| `day` in SHOWS | Meaning (Bonnaroo 2026 example) |
|----------------|----------------------------------|
| 0 | First festival day (Thu Jun 11, 6:00 AM – Fri 6:00 AM) |
| 1 | Second festival day |
| … | … |

- **`DAYS`** — Shown in “Browse by Day” and Pinned Shows headers (`Day 0 - Thu Jun 11`).
- **`DAY_OFFSET`** — Calendar **day of month** for timeline ISO dates (must align with `FESTIVAL_*` in `src/schedule_time.c`).
- Set `NUM_SCHEDULE_DAYS` in `src/schedule.h` to `len(DAYS)`.

`day` on each show row is the **calendar** day index (0 = first day of the weekend). Do not renumber for 6:00 AM boundaries; the code maps 12:30 AM sets to the correct festival day.

---

## Regenerating `src/schedule.c`

From the project root:

```bash
python scripts/generate_schedule.py
```

This overwrites `src/schedule.c` with:

- `SCHEDULE_STAGE_NAMES`, `SCHEDULE_STAGE_SHORT_NAMES`, `SCHEDULE_DAY_NAMES`
- `SCHEDULE_SHOW_COUNT`
- `s_shows[]` with `start_min` / `end_min` as minutes from midnight

Do not hand-edit `s_shows[]` in `schedule.c`; changes will be lost on the next generator run.

---

## Festival calendar (`src/schedule_time.c`)

These defines must match the real festival weekend (and `DAY_OFFSET` in the generator):

```c
#define FESTIVAL_YEAR 2026
#define FESTIVAL_MONTH 6
#define FESTIVAL_FIRST_DAY 11   /* first calendar day of the fest */
#define FESTIVAL_LAST_DAY 14    /* last calendar day of the fest */
```

Used for:

- **Now / Next** — Only active when the watch date falls inside this range.
- **Timeline pins** — Anchor at `FESTIVAL_FIRST_DAY` 6:00 AM local time via `schedule_festival_anchor_time()`.

If the festival spans a different month or length, update all three places: `FESTIVAL_*`, `DAYS` / `DAY_OFFSET`, and show `day` indices.

---

## Importing from a spreadsheet

1. Export columns: **Artist**, **Day** (0-based or map Thu→0), **Stage** (0-based), **Start**, **End** (24h `HH:MM` or separate hour/minute columns).
2. Paste or script into Python tuples for `SHOWS`.
3. Spot-check after-midnight rows (before 6:00 AM): they should use the calendar day you would see on a posted schedule, not the “festival day” label.
4. Run the generator and build.

Optional: extend `generate_schedule.py` to read CSV:

```csv
artist,day,stage,start_h,start_m,end_h,end_m
Artist Name,0,1,18,45,19,45
```

---

## Rebranding checklist

| Item | Location |
|------|----------|
| App display name & UUID | `package.json` → `pebble.displayName`, `pebble.uuid` (new UUID per app) |
| Root menu title | `src/app.c` → `"Bonnaroo 2026"` in `show_list_screen(AppScreenRoot, …)` |
| Timeline pin ID prefix | `src/schedule_format.c` → `schedule_build_pin_id` (`br26-%u`) |
| PKJS log / fallbacks | `src/js/app.js` |
| Stage highlight colors (Emery) | `src/app.c` → `stage_highlight_background()` |

Timeline requires a unique app UUID and enabling Timeline in the developer portal for each new app.

---

## Build

- **CloudPebble** — Open project; C sources live under `src/` (mirrored to `src/c/` for the builder).
- **Local** — Pebble SDK 3.x: `pebble build` from the project root (`wscript`).

Targets: `emery`, `diorite` (see `package.json`).

---

## Architecture (unchanged when swapping data)

| Layer | Role |
|-------|------|
| `scripts/generate_schedule.py` | Human-editable schedule → `src/schedule.c` |
| `src/schedule*.c` | Data, time math, conflicts, formatting |
| `src/app.c` | Menus, show detail, navigation |
| `src/timeline.c` + `src/js/app.js` | Watch → phone → Rebble Timeline API |

Features (Now, Next, Browse by Day/Stage, Pinned Shows, Also Playing, timeline add/remove) are data-driven once `schedule.c` and `schedule_time.c` are correct.

---

## Bonnaroo 2026 reference

- **96 sets**, **5 stages**, **4 days** (Thu–Sun June 11–14, 2026).
- Source notes in `scripts/generate_schedule.py` (Clashfinder export).

For questions about a specific field, compare a known set in `SHOWS` to its row in `s_shows[]` after generation and to what the watch shows in Browse by Day.
