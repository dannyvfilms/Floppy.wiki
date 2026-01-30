# Home and Media Lists

This page explains how the Home view and per‑media list pages behave: sorting, direction toggles, filters, and special handling for music and podcasts. For layout and display settings, see [Preferences](User-Guide/Preferences).

## Home sorting
The Home page shows your **In Progress** items (and Planned items if enabled in Preferences).

Sort options (stored per user):
- Upcoming
- Recent
- Completion
- Episodes Left
- Title

The Home sort is saved to your profile and reused on the next visit.

## Media list sorting + direction toggles
Each media type has its own saved sorting preferences:
- Sort field (Rating, Title, Progress, Start Date, End Date, Time Left)
- Sort direction (ascending/descending)
- Layout (grid/table)
- Status filter (All / Completed / In Progress / Planning / Paused / Dropped)

How direction toggles work:
- Selecting a sort you’re already on toggles **asc ⇄ desc**.
- New sorts pick a default direction (Title/Start Date/Time Left default to **asc**; Rating/Progress/End Date default to **desc**).

The list page remembers your choices per media type (TV, Movies, Games, etc.).

## Time‑left sort (TV only)
Time‑left sorting is available only on TV lists. It:
- Calculates episodes left and total time remaining (using per‑episode runtimes when available).
- Sorts active shows by least time left first.
- Groups in‑progress caught‑up shows, completed shows, and dropped shows after active items.

The list UI shows “Episodes Left” and “Time Left” columns when this sort is active.

## Filters (status, rating, collection)
List pages support:
- **Status** filter (All / Completed / In Progress / Planning / Paused / Dropped).
- **Rating** filter (Rated / Not Rated).
- **Collection** filter (Collected / Not Collected).
- **Search** within your list.

Collection filter notes:
- For TV/Anime, a show counts as collected if any episode is collected.
- Collection filtering applies to standard item lists; tracker‑based lists (music/podcasts) do not use collection state.

## Music and Podcast list behavior
Music and Podcast list pages show **trackers**, not individual items:
- **Music list** shows tracked **Artists** (not individual tracks).
- **Podcast list** shows tracked **Shows** (not individual episodes).

Sorting still works (Title, Rating, Start Date), but some item‑level filters (like collection) are not applicable.

## See also
- [Preferences](User-Guide/Preferences)
- [Search and Add](User-Guide/Search-and-Add)
- [Collection](Collection)
