# Changelog

All notable changes to this project are documented in this file.
The CI reads the section for each released version (`## vX.Y.Z`) into the release notes
and the plugin manifest.

## v1.2.7 - 2026-12-13
- **Fixed**: changes to the quality presets on the settings page (adding a quality, or renaming or
  editing one of the defaults) were not saved; after a reload the page showed the default presets
  again. (#10)

## v1.2.7-beta.1 - 2026-12-13
- **Fixed**: changes to the quality presets on the settings page (adding a quality, or renaming or
  editing one of the defaults) were not saved; after a reload the page showed the default presets
  again. (#10)

## v1.2.6 - 2026-11-21
- **Fixed**: on tablets and phones the page could no longer be scrolled after picking a download
  from an item's "⋮" menu — whether the quality picker or the *Download all* dialog was then
  cancelled or confirmed — until the page was reloaded. (#9)
- **Fixed**: a download no longer fails outright when the source carries a subtitle track that
  cannot be stored in an MP4 (a DVB recording with teletext, for example). The download is made
  without its subtitle tracks instead and shows a warning icon, with the reason as hover text. (#8)
- **New**: *Subtitles* settings — turn subtitle muxing off altogether, or list subtitle codecs
  (as Jellyfin shows them in an item's media info, e.g. `DVBTXT`) that are always left out. (#8)

## v1.2.6-beta.3 - 2026-11-01
- **Improved**: a finished download whose subtitle tracks had to be left out now shows a warning
  icon next to its download icon (hover for the reason) instead of a text label.

## v1.2.6-beta.2 - 2026-11-01
- **Fixed**: a download no longer fails outright when the source carries a subtitle track that
  cannot be stored in an MP4 (a DVB recording with teletext, for example). The transcode is
  retried without the subtitle tracks and the finished download is marked *no subtitles*, with
  the reason as hover text. (#8)
- **New**: *Subtitles* settings — turn subtitle muxing off altogether, or list subtitle codecs
  (as Jellyfin shows them in an item's media info, e.g. `DVBTXT`) that are always left out, so a
  known-bad format costs no retry. (#8)

## v1.2.6-beta.1 - 2026-11-01
- **Fixed**: on tablets and phones the page could no longer be scrolled after picking a download
  from an item's "⋮" menu — whether the quality picker or the *Download all* dialog was then
  cancelled or confirmed — until the page was reloaded. (#9)

## v1.2.5 - 2026-10-05
- **New**: support for a remote encoder such as ffmpeg-over-ip. A *Server address for the encoder*
  setting under *Remote encoder* lets ffmpeg on another machine reach Jellyfin, and a *Request the
  intermediate transcode as MPEG-TS* setting (for ffmpeg-over-ip v5 and newer) keeps downloads from
  stopping early. Background and setup in `docs/remote-encoder.md`. (#7)
- **Improved**: when ffmpeg finishes but its output never reaches the Jellyfin side, the download
  now fails with a message that names the missing file and explains what to configure.
- **Improved**: hovering the red retry icon of a failed download now shows the reason for the
  failure.
- **Fixed**: a download whose intermediate stream ends early is now reported as a failure instead
  of being offered as a finished, cut-short file.

## v1.2.4-beta.9 - 2026-09-21
- **New**: *Request the intermediate transcode as MPEG-TS* setting under *Remote encoder*, for
  ffmpeg-over-ip v5 and newer. Through its file tunnel a download could stop after a few minutes
  because the plugin caught a fragment header of the intermediate MP4 before ffmpeg had finished
  it; MPEG-TS is written sequentially and is not affected. Off by default; the finished download
  is a regular MP4 either way. Background in `docs/remote-encoder.md`. (#7)
- **Fixed**: a download whose intermediate stream ends early is now reported as a failure
  ("The transcode stream ended early") instead of being offered as a finished, cut-short file.

## v1.2.4-beta.8 - 2026-09-21
- **Improved**: when ffmpeg finishes but its output never reaches the Jellyfin side (a remote
  encoder whose files are not shared with Jellyfin), the download now fails with a message that
  names the missing file and explains what to configure, instead of a silent failure. The plugin
  also waits a few seconds for a remote encoder's last writes to arrive before giving up. (#7)
- **Improved**: hovering the red retry icon of a failed download now shows the reason for the
  failure, so it can be understood without opening the Jellyfin log.
- The settings page and README now describe what a remote ffmpeg needs to reach: this server, the
  media files and the plugin's work folder.

## v1.2.4-beta.7 - 2026-09-20
- **New**: a *Server address for the encoder* setting for setups where ffmpeg runs on another
  machine (e.g. ffmpeg-over-ip). Enter the address at which the ffmpeg host can reach Jellyfin and
  transcoded downloads work again; leave it empty for the usual same-machine setup. (#7)

## v1.2.4-beta.6 - 2026-09-13
- On Jellyfin 12 the header icon for a minimized download is now the leftmost icon in the header's
  icon row, so Jellyfin's own icons keep their usual positions.

## v1.2.4-beta.5 - 2026-09-13
- On Jellyfin 12 the header icon for a minimized download now sits between the cast and search
  icons instead of squeezed against the profile picture, so the spacing matches the other icons.

## v1.2.4-beta.4 - 2026-09-13
- On Jellyfin 12 the header icon for a minimized download now looks exactly like Jellyfin's own
  header icons: same size and alignment, the same hover effect, and the progress badge no longer
  crowds the profile icon next to it.

## v1.2.4-beta.3 - 2026-09-13
- **Fixed**: on Jellyfin 12 the progress badge on the header icon was partly cut off by the round
  button shape.

## v1.2.4-beta.2 - 2026-09-13
- **Fixed**: on Jellyfin 12 the icon for a minimized download did not appear in the header (it fell
  back to a floating button in the bottom-right corner). It now sits among the other header icons,
  next to the user menu, like it does on Jellyfin 10.11.

## v1.2.4-beta.1 - 2026-09-13
- **Fixed**: on Jellyfin 12 the Download button did nothing — no quality picker, no download. The
  plugin now signs in to the server the way Jellyfin 12 requires, while staying fully compatible
  with Jellyfin 10.11.

## v1.2.3-beta.4 - 2026-08-16
- **Fixed**: downloading a single episode headed its group with the episode title instead of the
  series, so the panel read "Road Rage Vigilante or Family Protector?" twice with no clue which show
  it belonged to. The group is now headed with the series and the episode names its own row.

## v1.2.3-beta.3 - 2026-08-16
- **One Downloads panel for everything**: every download you start now lands in a single panel, one
  group per movie, series or season, each labelled with its own title. Starting a second batch while
  the first is still running no longer hides the first — they sit under each other, the header badge
  reflects the whole queue, and each group can be dropped on its own with its ✕ while the rest keeps
  going.

## v1.2.3-beta.2 - 2026-08-14
- **Fixed**: the progress badge on the header icon stayed on 0% for a "Download all" batch until a
  whole episode had finished. It now follows the actual progress of the episodes being transcoded,
  and when several downloads are minimized at once the percentage is weighted by how much work each
  one represents.
- The button that closes a download panel now reads **Cancel** while transcodes are still running —
  it stops them — and only becomes **Close** once everything has finished.

## v1.2.3-beta.1 - 2026-08-14
- **Minimize a transcode**: the progress dialog no longer holds the screen for the whole transcode.
  **Minimize** parks it — the transcode keeps running — and a download icon with a progress badge
  appears in the header. Click it to bring the panel back; the badge turns green when the file is
  ready. Clicking outside the dialog now minimizes it too, so a stray click can no longer throw away
  a transcode. **Cancel** is still the only thing that stops a job. Works for single downloads and
  for "Download all".
- **Reloading the page no longer loses a transcode**: after a refresh — or when you come back to
  Jellyfin later — running and finished downloads are picked up again and wait behind the same
  header icon, so a file that finished while you were away is still one click away.

  Thanks to [@ndom91](https://github.com/ndom91) for the suggestion.

## v1.2.2-beta.1 - 2026-07-02
- **Fixed**: the plugin failed to load — showing status **"NotSupported"** — on any Jellyfin 10.11.x
  release older than the exact patch it was built against (e.g. on 10.11.8). It was compiled against
  too new a Jellyfin version; it now targets the minimum 10.11 and loads on every 10.11.x server.

  Thanks to [@riendril](https://github.com/riendril) for the detailed report and fix.

## v1.2.1-beta.3 - 2026-06-30
- **Fixed**: the quality picker could still fall through to a normal download — showing no picker —
  when **Download** was clicked quickly after opening a menu, or when a menu had been open for a
  while. The picker now reliably appears in those cases.

## v1.2.1-beta.2 - 2026-06-30
- **Fixed**: choosing **Download** from a card's `⋮` menu on a detail page now acts on the card you
  clicked, not on the page's own item. Downloading a single episode from a series or season page, or
  a "More Like This" title from a movie page, now opens the picker for the right item — instead of
  the series (which failed) or the current movie (which downloaded the wrong title).

## v1.2.1-beta.1 - 2026-06-30
- **Fixed**: the quality picker now also appears when you choose **Download** from a card's `⋮`
  menu on the home and library pages — previously it only worked from an item's detail page.
  Items the plugin can't transcode now fall through to Jellyfin's normal download instead of
  doing nothing.

  Thanks to [@Reaster0](https://github.com/Reaster0) for the fix.

## v1.2.0-beta.1 - 2026-06-27
- **Max cache size (GB)**: a new setting caps the total size of cached transcodes. Once the cache
  passes the limit, the oldest finished files are removed first to make room; a download that is
  still in progress is never deleted. Leave it at 0 to keep the cache unlimited (previous behaviour).
- **Fixed**: the quality picker no longer takes over the download buttons in Jellyfin's subtitle
  search dialog, so downloading a subtitle works normally again.

  Thanks to [@Reaster0](https://github.com/Reaster0) for reporting both issues and proposing fixes.

## v1.1.1 - 2026-06-09
- Cancelling a download now reliably stops the transcode, and a cancelled download can no longer
  keep running and finish in the background.
- The "max concurrent transcodes" setting now takes effect immediately, without a server restart.
- Closing a download dialog always stops its background polling and cleans up.
- Hardening of the cache handling and of how item names are shown in the dialogs.

## v1.1.1-beta.1 - 2026-06-09
- Cancelling a download now reliably stops the transcode; a cancelled download can no longer keep
  running and finish in the background.
- The "max concurrent transcodes" setting now applies immediately, without a server restart.
- Closing a download dialog always stops its background polling and cleans up.
- Internal hardening of the cache handling and of how item names are shown in the dialogs.

## v1.1.0 - 2026-06-08
- **Download all** for a whole season or series: pick one quality, follow a per-episode progress
  list with a download icon for each finished episode, or grab the **Original** files. The bulk
  button unlocks once every episode is ready.
- **Cache reuse**: downloading the same item and quality again is served instantly from the last
  transcode instead of re-encoding (finished files are kept for 7 days by default).
- **Subtitles**: embedded and external text subtitle tracks are muxed into the download as
  selectable soft tracks.
- **No upscaling**: qualities above the source are hidden, and a mixed-resolution batch falls back
  to the best quality each episode's source allows.
- **Redesigned settings page**: edit quality presets in a table, a prerequisite check for the File
  Transformation plugin, and maintenance buttons to stop all transcodes or clear the cache.
- A running transcode is never auto-cancelled; cleaning up abandoned transcodes is opt-in.

## v1.1.0-beta.9 - 2026-06-08
- Settings: move the "Offer Original" option down to the Quality presets section, since it is one
  of the download options offered alongside the transcode qualities.

## v1.1.0-beta.8 - 2026-06-08
- The default retention for finished transcode files is now 7 days (was 1 day).

## v1.1.0-beta.7 - 2026-06-08
- A running transcode is now never auto-cancelled, and auto-cancellation is off by default. When
  you do turn it on, it only drops jobs that are still queued (not started yet); anything already
  transcoding always runs to completion.

## v1.1.0-beta.6 - 2026-06-08
- The "Download all" batch grace is now configurable (default one day), and there is a switch to
  turn off auto-cancellation entirely, so large batches or slow software encoding are not
  interrupted when you look away.
- Settings: add a "Stop all transcodes now" button and a "Clear cached files now" button.

## v1.1.0-beta.5 - 2026-06-08
- Fix "Download all" stopping after a few episodes: a backgrounded browser tab no longer causes
  the remaining episodes in a batch to be cancelled, so the whole set finishes.

## v1.1.0-beta.4 - 2026-06-08
- "Download all": add the **Original** option (it was only on single items), so you can grab every
  episode's original file, with no transcode, for a whole season or series.

## v1.1.0-beta.3 - 2026-06-08
- Fix the redesigned settings page styling not loading, so the quality preset table and the
  prerequisite banner now render at the right size.

## v1.1.0-beta.2 - 2026-06-08
- Repeat downloads are served from cache: download the same item and quality again while the
  previous transcode is still cached and it is offered instantly instead of being re-encoded.
- Redesigned settings page: edit the quality presets in a simple table instead of raw JSON, and a
  banner tells you when the required File Transformation plugin is missing or needs a restart.

## v1.1.0-beta.1 - 2026-06-08
- "Download all": the bulk button now unlocks only once **every** episode has transcoded
  successfully. If an episode fails, a **retry** button appears next to it to re-run just that
  one, and the bulk button stays locked until it succeeds.
- "Download all": per-episode quality fallback — when you pick a quality that is higher than an
  episode's source, that episode now downloads at the best quality its source allows instead of
  being skipped, so a mixed-resolution season still completes.

## v1.0.6 - 2026-06-07
- "Download all": keep the bulk download button locked until every episode has finished, add a
  download icon next to each finished episode, and fix the progress-list spacing.

## v1.0.5 - 2026-06-07
- Add **Download all** for series and seasons: pick one quality and download every episode, with
  a per-episode progress list and a download icon for each finished episode.
- Automatically retry an episode once if the server transcode hiccups during a large batch.

## v1.0.4 - 2026-06-07
- Embed selectable subtitle tracks in transcoded downloads so you can pick them in your player.

## v1.0.3 - 2026-06-07
- Fix downloads not working in the native Jellyfin apps (Android and the iOS Jellyfin Mobile app).

## v1.0.2 - 2026-06-07
- Close the "..." menu when the download quality picker opens.

## v1.0.1 - 2026-06-07
- Fix the download button not appearing in the web client.

## v1.0.0 - 2026-06-07
- Initial release.
- Adds a quality picker to Jellyfin's **Download** action in the web client and the official
  mobile apps: download the **Original**, or a smaller server-side transcode
  (**480p / 720p / 1080p / 4K**, configurable).
- Reuses Jellyfin's own encoder (NVENC / QSV / VAAPI / software), so **no API key is required**.
- Output is a faststart **MP4** with a progress bar, cancel support, proper file names
  (including `Show SxxExx Title`), and **no upscaling** (qualities above the source are hidden).
- **Settings page**: video codec, audio bitrate and channels, "Original" toggle, max concurrent
  transcodes, orphan timeout, retention/cleanup days, and quality presets.
- **Scheduled cleanup** task removes finished transcode files after the configured retention.
- **Dual-licensed**: free under AGPL-3.0 for personal, home, and non-profit use; a separate
  commercial license is available for closed-source or commercial use.
