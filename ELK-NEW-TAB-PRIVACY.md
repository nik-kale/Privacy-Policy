# Privacy Policy for Northlight (formerly Elk New Tab)

Effective date: December 12, 2026

Northlight is designed to work without a Northlight account or backend. This policy explains which data
stays in the browser and when an optional feature contacts another service.

## Data Northlight stores

Northlight stores the following data in Chrome extension storage and IndexedDB:

- Appearance, layout, visibility, search-provider, and focus-timer preferences
- Quick links and quick-link groups
- Tasks, scratch notes, daily focus, quotes, and focus history
- Ambient Scenes and schedules
- Images and videos selected by the user
- Living background settings and saved color palettes
- Cached weather results when weather is enabled
- A copy of the current background's colors and a small, low-resolution picture of it in the
  extension's own local storage, so the next new tab can show it before the app loads

Media, notes, tasks, and focus history remain in the local browser profile.

## Living backgrounds and photo palettes

Living backgrounds are drawn on the device. The sun's position is calculated locally from the
weather location when weather is on. When weather is off, Northlight estimates a rough location from the
browser's time zone alone; nothing is looked up or sent.

When the user picks a photo to make a palette, Northlight reads it in the page, keeps only the resulting
colors, and does not store or send the photo.

## Desktop wallpaper pictures

Saving a desktop wallpaper draws the current background in the page and saves it as a picture in the
browser's downloads folder. Nothing is uploaded. If the user chooses to include all screens, Chrome
asks for permission to see the connected screens; Northlight reads only their sizes, positions, pixel
density, and names to size each picture, and does not store or send them.

## Optional Chrome Sync

Chrome Sync is off by default. If the user enables it, Northlight stores only these small values in
`chrome.storage.sync`:

- Theme, accent, time format, greeting, Minimal mode, quiet corner, chime, and search-provider
  preferences
- Widget visibility and order
- Quick links and quick-link groups
- Quote rotation preferences

Chrome Sync is operated by Google and may transfer these values through the user's signed-in Chrome
account. Northlight does not operate or receive this data. Disabling sync removes Northlight's synced record.

## Optional weather

Weather is off by default. Enabling it requires a clear user action and optional access to:

- `https://geocoding-api.open-meteo.com`
- `https://api.open-meteo.com`

Northlight sends the manually entered city name to Open-Meteo's geocoding service. It then sends the
returned latitude and longitude to Open-Meteo's forecast service, which returns the current
temperature, conditions, wind, cloud cover, humidity, and precipitation. Northlight does not request the
device's location. Results are cached locally and refreshed on their own at most every 30 minutes,
only while a Northlight tab is visible. Open-Meteo's own privacy terms apply to those requests.

Disabling weather removes the optional host permission and clears the cached location and result.

## Search and links

When the user submits a web search, the search terms are sent to the provider selected in Northlight.
Supported built-in providers are DuckDuckGo, Google, Bing, and Brave Search. A custom provider can
be configured with an `http` or `https` address containing `{query}`.

Opening a quick link navigates the current tab to the address saved by the user. Northlight does not
inspect the destination page.

## Optional bookmark import

Northlight can request Chrome's `bookmarks` permission after the user chooses **Import bookmarks**. Northlight
reads up to 50 bookmark names and addresses, copies safe `http` and `https` entries into local quick
links, and removes bookmark access when the import finishes. Northlight does not edit browser bookmarks.

## Data Northlight does not collect

Northlight does not include:

- Analytics, advertising, affiliate links, or tracking pixels
- A Northlight account or remote Northlight database
- Browsing-history collection
- Remote executable code
- Sale or sharing of user data

## Retention, export, and deletion

Data remains until the user resets Northlight, clears extension storage, removes the Chrome profile, or
uninstalls the extension. Northlight provides a versioned export and import flow for settings and local
media. The reset control deletes local settings and IndexedDB media and removes Northlight's Chrome Sync
record.

Imported backups restore weather and Chrome Sync in the off state so each device requires a fresh
opt-in before making a network request.

## Security

Northlight validates imported backups and uploaded media before storage. Local access is limited to the
extension's own origin. Required permissions are limited to `storage` and `unlimitedStorage`.

## Changes

Material changes will be reflected in this document and in the Chrome Web Store listing. The
effective date will be updated when the policy changes.

## Contact

Privacy questions can be opened in the repository's
[GitHub Issues](https://github.com/nik-kale/Privacy-Policy/issues).
