# Search and Add

Yamtrack's search lives in the top bar and is the fastest way to add items. It respects your enabled media types, supports multiple sources per type, and includes a barcode scan flow for books.

## Search dropdown and enabled media types
- The media type dropdown is populated from your enabled media types (Settings -> Sidebar; see [Preferences](User-Guide/Preferences) for related settings).
- Disabled types are removed from the dropdown (and from the sidebar, calendar, and notifications).
- Your last used search type is remembered; if you are on a TV Season page it defaults to TV.

## Search sources and results
- Search results show a Source picker (e.g., TMDB, MAL, IGDB, OpenLibrary, MusicBrainz) based on the current media type.
- You can toggle between grid and list layouts on the results page.
- Music searches return separate sections for Artists, Albums, and Tracks.
  - Clicking an Artist or Album result creates it and takes you to its detail page.

## Adding items and tracking basics
- Click a poster/card to open the item detail page (see [Media Details and Tracking](User-Guide/Media-Details-and-Tracking)).
- Use the track/edit button on a result card to add it to your tracker.
  - You can set status (Planning, In progress, Completed, Paused, Dropped), score, and progress.
- Use the Lists button to add items to custom lists.
- For manual entries, use "Create Custom" from the sidebar.
- Integrations and imports can add and update items automatically (see [Media Import Configuration](Media-Import-Configuration)).

## Book barcode scanning (ZXing + image upload)
- When the search type is Book, a camera icon appears in the search field.
- Clicking the icon lets you upload a photo; Yamtrack uses ZXing to decode the barcode.
- If a valid ISBN is found, it is inserted into the search box and the search runs automatically.
- If decoding fails, a toast explains the error and you can retry or type the ISBN manually.

Tips for better scans:
- Use a clear, well-lit photo with the full barcode visible.
- Crop tightly to the barcode if possible.
- If a scan fails, try entering the ISBN directly.

## Common errors and expected behavior
- "No results found": try another source, a different keyword, or a broader search.
- Media type missing from dropdown: re-enable it in Settings -> Sidebar.
- Search results look outdated: clear the search cache in Settings -> Advanced (cache expires after ~24 hours).
- Barcode scan error: refresh the page to reload ZXing, use a clearer image, or enter the ISBN manually.

## See also
- [Media Details and Tracking](User-Guide/Media-Details-and-Tracking)
- [Home and Media Lists](User-Guide/Home-and-Media-Lists)
- [Preferences](User-Guide/Preferences)
- [Media Import Configuration](Media-Import-Configuration)
