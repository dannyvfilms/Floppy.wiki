# Media Details and Tracking

The media detail page is the control center for an item: it shows provider metadata, your tracking status, and your activity history. Most media types share the same structure, with extra behaviors for music and podcasts.

## What you can do on detail pages
- Add an item to your tracker/library from the primary button at the top.
- Edit status, progress, score, start/end dates, and notes through the track modal.
- Review the **Your History** panel for progress or last played, and expand past repeats or sessions.
- Use **Actions** to add items to custom lists, open a filtered [History](User-Guide/History) view, or sync metadata.
- Browse related items when the source provides them.

## Episode and track interactions
- **TV/Anime/Seasons:** episode rows include Track, Lists, and History buttons; last watched and collection info appear under the episode.
- **Music albums:** each track has its own track modal, history info, and optional list/history buttons once tracked.
- **Podcasts:** episode lists support tracking plays per episode and include a "Mark All Played" action when unplayed episodes exist.

## Collection metadata and fetching state
- The **Collection** panel appears on detail pages for non-podcast items (public views hide it).
- TV/Anime shows and seasons display collected season/episode counts, while episodes can show collected resolution.
- Items show available metadata such as resolution, HDR, audio codec/channels, bitrate, and collected date.
- If collection data is missing and Plex is connected, the page triggers a background fetch and shows a "Fetching collection data in background..." banner. The page auto-refreshes when data arrives.

## Music and podcast detail behavior
- **Music:** artist pages link to album detail pages; album pages link back to artists. Artist/album pages show history summaries and provide history links filtered to that artist or album.
- **Podcast:** show detail pages track at the show level, with per-episode play tracking underneath. History links open a filtered view for the show while episode modals show per-episode plays.

## See also
- [Search and Add](User-Guide/Search-and-Add)
- [Home and Media Lists](User-Guide/Home-and-Media-Lists)
- [History](User-Guide/History)
- [Preferences](User-Guide/Preferences)
- [Collection](Collection)
