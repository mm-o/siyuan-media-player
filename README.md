# SiMedia for SiYuan

**A multi-source media player, cloud media center, and timestamp-note workspace for SiYuan Note**

Turn SiYuan Note into a unified player, cloud-drive media browser, timestamp recorder, and study-oriented media workspace.  
Supports local media, BBLL, TTVV, OpenList, WebDAV, Baidu Netdisk, Aliyun Drive, Quark, 115, 123 Pan, OneDrive, S3, and more.

[![Version](https://img.shields.io/badge/version-2.5.5-blue.svg)](https://github.com/mm-o/siyuan-media-player)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![SiYuan](https://img.shields.io/badge/SiYuan-3.0+-orange.svg)](https://github.com/siyuan-note/siyuan)

**🌐 [Official Site](https://simedia.745201.xyz) · 💳 Use the WeChat Mini Program “思源插件助手” to purchase · 👥 [QQ Group](https://qm.qq.com/q/wpHDtsfxCw) · 📝 [Changelog](./更新日志.md)**

**[Playback Integration API v1](https://github.com/mm-o/siyuan-media-player/blob/main/docs/PLAYBACK_INTEGRATION_API_V1.md)**

---

## Latest Update

### v2.5.5 Release Notes (2026.12.27)

#### 🧹 One-Click Settings Reset & Storage Optimization
- **One-Click Settings Reset**: Added a "Reset to Defaults" button to the top toolbar of the Settings panel (visible on Playback / Subtitles & Danmaku / Notes & AI tabs). After confirmation, all settings revert to defaults while automatically stripping legacy deprecated keys from `settings.json` and removing stale files/folders outside the active whitelist; Pro license, accounts, TVBox sources, media library, favorites, and play history remain untouched.
- **Play-State Compaction & LRU Cap**: `play-state.json` keeps the latest 30 full history entries, compacts older progress-only entries down to minimal fields, filters out ineffective checkpoints (`< 5s` or finished `> 95%`), and caps progress-only entries at 200 via LRU; legacy files are automatically compacted once on startup.
- **Reduced Disk Writes & Sync Overhead**: Persisted playback progress and duration in whole seconds, short-circuiting new entries under 5s and repeated updates within 2s to cut redundant disk I/O and SiYuan cloud sync traffic.
- **Automatic Legacy Account Cleanup**: Automatically removes dead account records from deprecated platforms in `accounts.json` on startup without affecting active or extension-added platforms.

### v2.5.4 Release Notes (2026.12.26)

#### 🎮 Mini Player, Picture-in-Picture & Control Polish ([#187](https://github.com/mm-o/siyuan-media-player/issues/187))
- **Direct Mini Player & System PiP Buttons**: Split Mini Player and native Picture-in-Picture into two dedicated default-visible toolbar buttons on the player tab, eliminating the extra detour through the mini popup; kept the mini popup header minimal with Minimize / Expand / Close.
- **Return to Tab on PiP Exit**: Handled the native `leavepictureinpicture` event so clicking "Back to tab" in the system PiP window focuses or reopens the player tab instead of leaving it hidden.
- **Keyboard Shortcuts in Mini Player**: Enabled `Space / ← / → / ↑ / ↓` shortcuts inside the mini popup (with automatic button blur after clicks) while preventing accidental triggers while typing in SiYuan editors or inputs.
- **Fixed Control Auto-Hide & Removed Gradient Masks**: Rebuilt control auto-hide so controls immediately disappear when the pointer leaves the player; removed top/bottom gradient bars on both the tab player and mini popup while keeping crisp drop/text shadows for readability on bright video frames.

### v2.5.3 Release Notes (2026.12.24)

#### 🎬 TVBox Management & Speed Upgrades
- **Unified Source Config & Site Management**: Merged TVBox source configuration and site toggles into a single dialog with keyword filtering, Select All / Disable All, and one-click saving.
- **12-Way Parallel Site Availability Probe**: Added fast parallel site probing with per-site latency/item badges and one-click "Keep Working Only" to filter out dead or empty sites.
- **Instant Load on Refresh & Restart**: Cached parsed TVBox site lists locally so refreshes and restarts skip re-downloading remote subscriptions; also automatically unwraps local proxy live URLs and prevents duplicate query parameters.
- **Instant Active Tab Highlight**: Switching TVBox sites or categories now updates active highlights immediately before the feed finishes loading.

#### 🎨 UI Polish & Status Consistency
- **Unified Player Topbar Icons**: Standardized Screenshot, Timestamp, Loop Segment (new A-B range icon with active highlight), Media Notes, Playlist, and Quick Note buttons to matching 20px rounded-stroke icons with consistent press feedback.
- **Redesigned Shift+Click Timestamp & Loop Panel**: Rebuilt as a frosted-glass floating card with Timestamp / Loop Segment tab switching, editable `MM:SS` inputs, quick nudge pills, a dual-handle visual A-B range slider, one-click "Use Current", and a dedicated global offset row.
- **Cleaner Left Site Rail**: Removed the redundant login dot on the left rail and tightened rail width for balanced left/right spacing.
- **Aligned Account Center Cards**: Unified the Membership card's site toggle bar and platform metric tiles to identical heights and aligned divider lines; updated YouTube's verified badge to primary color so it clearly contrasts with the warning badge when verification is needed.

#### 🐛 Playback, History & Sync Fixes
- **Fixed Blank Player Tab (Audio Only) When Switching Videos**: Fixed passing the `Tab` object instead of `tab.headElement` to SiYuan's `Wnd.switchTab`, which caused SiYuan to hide all tab panels with `fn__none`, and added stage mount/connection guards.
- **One-Click View Mode Cycling**: Clicking the Media Center view icon now cycles directly through Grid → List → Detail and saves the preference without opening a dropdown menu.
- **No Forced Pause on Loop Segment Capture**: Marking loop start/end points or opening the Shift+Click panel no longer pauses playback, seamlessly entering A-B loop playback.
- **Fixed History Recording, 30-Item Cap & Real-Time Cross-View Sync**: Fixed played items not being recorded to history, capped history to the 30 most recent items, unified real-time sync across Media Center Tab, Sidebar, and in-player playlist, and added Clear History / Clear Favorites buttons and aligned context menus to the Media Center.
- **Fixed Quick Note Popup Header Layout**: Restored `.smp-panel` scoping on the moved quick-note dialog header so the `+` button no longer renders oversized or stacks vertically.

### v2.5.2 Release Notes (2026.12.24)

#### ⚡ Instant Startup & 33% Smaller Package
- **Instant Plugin Startup**: Top bar and sidebar icons now mount immediately on launch while settings, membership checks, and extension sync run in the background—eliminating the ~10-second startup delay.
- **~33% Smaller Package**: Replaced heavy audio metadata dependencies with a lightweight built-in tag/cover reader and optimized the preview image, reducing the package from 1.52 MB to 1.03 MB.

#### 🔐 Login Flow, Account Center & Extension Architecture
- **Faster, Reliable Douyin QR Login**: Fixed the issue where confirming on mobile triggered a false QR timeout without signing in; sped up QR generation and post-login sync.
- **YouTube Browser Auth First & Direct Cookie Verify**: Made one-click browser authorization the primary YouTube sign-in option with mobile QR collapsed as a secondary toggle; replaced the broken embedded web verification window with direct browser cookie paste.
- **Unified Login Loading Animation**: Replaced the loading indicator with a clean minimal spinner shown consistently across Bilibili, Douyin, Hongguo, and YouTube during QR generation, scan confirmation, and account sync.
- **Aligned Account Center & Sidebar**: Replaced the redundant "Sync All" button in the Account Center with direct Extension Pack import/update controls, added the compact inline site toggle bar inside the Membership card with balanced card heights, and fixed the hidden Sign Out button for YouTube in the sidebar.
- **Cleaner Extension Isolation**: Moved site-specific login specs, signing helpers, and web-verify rules into the encrypted extension bundle, keeping the main plugin completely neutral and easy to extend.

#### 🐛 Link Interception & Favorite Deletion Fixes
- **Fixed Bilibili Links Without Timestamps**: Clicking Bilibili video links in notes or web-shared links without timestamps now opens directly in the built-in player instead of jumping to an external browser.
- **Fixed Deleting Legacy TVBox Favorites**: Resolved the deletion error on favorites and added fallback matching so legacy or broken favorites can always be removed cleanly.

### v2.5.1 Release Notes (2026.12.24)

#### 📱 Complete Mobile Overhaul
- **Direct Media Center & Player**: Opening SiMedia on mobile now launches a unified full-screen experience with one-tap switching between Media Center and Player—no nested desktop sidebar, with full safe-area support and system back-button handling.
- **Bottom Mini-Bar & Clean Teardown**: Returning to notes or browsing the Media Center keeps playback alive in a compact bottom mini-bar (cover, title, play/pause, close); tapping close immediately stops and unloads the player with zero lingering audio.
- **Streamlined Mobile Header & 2-Column Wall**: Collapsed desktop toolbar clutter into compact Search and More icons on the right of the site bar (search expands on demand and never crowds folder breadcrumbs); switched phone grids to a clean 2-column poster wall, kept touch detail actions visible, and made all dialogs responsive.

#### 🐛 Bilibili Playback & Cover Fixes
- **Fixed Bilibili Playback Failures**: Automatically supplies device fingerprints to avoid empty risk-control responses, fixes redirect stream ordering with multi-tier fallbacks, enables direct guest playback without logging in, and fixes extension proxying when SiYuan access auth is enabled.
- **Fixed Missing Bilibili Covers on Mobile & HTTPS Browsers**: Applied no-referrer image loading across the Media Center, detail page, and mobile mini-bar so covers display reliably everywhere.

### v2.5.0 Release Notes (2026.12.24)

#### 🎨 Redesigned Media Hub, Sidebar & Unified Look
- **Modern Media Hub & Multi-View Layouts**: Upgraded to an adaptive poster masonry wall with persisted Grid, List, and Detail views; unified the site navigation rail, icons, and collapsed styling.
- **Persistent In-Page Episode Details**: Open series and collections directly inside the page with descriptions, source lines, and episode lists—watch in split view while switching episodes on the left; large collections in the sidebar now collapse into chunks for smooth browsing.
- **Streamlined 4-Panel Sidebar**: Consolidated into Playlist, Assistant, Notes, and Settings using native SiYuan themes; rebuilt the Playlist into a compact, flat drill-down panel with unified previous/next playback queues across all views.
- **Cohesive Status & Loading Animations**: Added unified vector animations for loading, empty, search, login, and error states, plus a compact inline loading badge for narrow sidebars.

#### 🌐 Expanded Multi-Platform Playback
- **Full YouTube Support**: Search, browse feeds, inspect details, load multilingual subtitles, and play in high quality.
- **Faster Douyin Playback & Comments**: Direct accelerated playback with local stream relay, multi-quality switching, comments/replies browsing, and fixes for stray browser protocol prompts.
- **Deep Hongguo Short-Drama Integration**: QR login, cloud history and favorites sync, official danmaku, deduplicated quality tiers, and automatic resume from watch history.
- **Better Bilibili & Smart Link Import**: Improved stream route priority and single-episode URL import; paste share text or links from supported platforms to automatically fetch titles, covers, durations, and episode lists.
- **Cleaned Up Legacy Sources**: Removed deprecated social short-video scrapers (Xiaohongshu, Kuaishou, Weibo, AcFun, Pixiv), legacy BiliBite, and torrent streaming to keep the core fast and reliable.

#### 🎬 Rebuilt TVBox Media Center
- **Built-In Config & Full-Format Parsing**: Configure subscriptions, multi-repo links, media APIs, and live TV lists in a native dialog synced across devices; supports internationalized domains, commented configs, hidden image payloads, encrypted subscriptions, and clearly reports playable counts while skipping Android-only sources.
- **Native Multi-Protocol Support**: Supports standard media APIs, remote sources, common App-style and rule-based sources, plus grouped live TV channels.
- **Poster Wall & Per-Site Controls**: Replaced nested folders with a clean site switcher bar, category filter pills, and a poster wall with batch enable/disable management and one-click right-click disabling.

#### 🤖 AI Assistant, Subtitle Extraction & Note Workflow
- **Integrated AI Summary in Assistant**: Replaced the legacy third-party summary service by directly reusing SiYuan's built-in AI settings—no duplicate API keys needed; streams timestamped summaries and exports to SiYuan notes in one click.
- **Automatic Subtitle Extraction & Transcription**: Uses local FFmpeg on desktop to extract embedded soft subtitles first, or extract audio for speech-to-text transcription when no subtitles exist, with one-click environment checks in Settings.
- **Unified Notes & Danmaku**: Standardized timestamp, loop segment, note, and AI summary titles to “Title - Episode”; upgraded sidebar danmaku and subtitles to smooth windowed rendering with danmaku track switching.

#### 🔐 Membership & Site Extension Bundle
- **Offline Multi-Device Verification**: Membership verification now works seamlessly over LAN and Docker, with WeChat Mini Program QR binding and automatic post-payment sync.
- **On-Demand Site Extension Bundle**: Online site adapters are packaged as a separate extension bundle to keep the core plugin lightweight; import, update, remove, or toggle individual sites in Settings → Account.
- **Unified Account Management**: Aligned the Account Center and Settings → Account views; Pro membership clearly focuses on SiPan cloud drives, private media servers, AI summaries, deep note workflows, and extension bundle support.

#### 🛠️ Playback Engine, Multi-Window Storage & Stability
- **Fixed Ghost Audio on Tab Close**: Closing a foreground player tab now immediately halts all media elements and decoders so audio never lingers in the background.
- **Smoother Binge-Watching & Mini Window**: Added next-episode preloading/prewarming and persistent playback speed across episodes; isolated danmaku and subtitles on episode switches to prevent leftover overlays; refined floating mini-window aspect adaptation, corner resizing, geometry memory, and native PiP controls.
- **Safer Multi-Window Storage**: Added cross-window locking, disk merge before saving settings/accounts/favorites, and automatic flush when hiding or closing the window.
- **Streamlined Settings & Fixes**: Unified the 4-tab Settings layout, defaults, and copy; fixed the “Intercept Media Links” toggle and search result click handling.

### v2.4.5 Release Notes (2026.12.15)

#### ⚡ Unified Native Mini / Picture-in-Picture Window
- **Single Unified Floating Window** ([#184](https://github.com/mm-o/siyuan-media-player/issues/184)): The player control bar “PIP” button, bottom status bar mini button, and context menu / command palette “Background Play” now all open the same draggable native ArtPlayer floating window (`art.mini`), eliminating the split between two different mini players.
- **Zero-Reload Singleton Switching**: Foreground tabs and the floating mini window share one persistent player instance by moving DOM nodes instead of recreating the player—no re-resolving URLs or re-buffering. Removed the legacy `MiniPlayer` component and status-bar polling in favor of event-driven updates.
- **Upgraded Mini Controls**: Draggable with persisted viewport-clamped position, featuring hover controls—top title + Minimize / Expand / Close, center Previous / Play-Pause / Next, and a draggable bottom progress bar with time, `-10s`, `+10s`, and Mute, all using native ArtPlayer tooltips.

#### ✨ Native Play Modes & Playback Policies
- **Unified Play Modes** ([#183](https://github.com/mm-o/siyuan-media-player/issues/183)): Consolidated into `List Loop / Single Loop / Shuffle / Stop After End` (defaulting to List Loop) directly inside the player settings panel (legacy `loopPlaylist` / `loopSingle` switches migrate automatically) with wrap-around playlist stepping.
- **Instance-Scoped Pin Controls** ([#93](https://github.com/mm-o/siyuan-media-player/issues/93)): Added a “Pin Controls” toggle in the player settings panel to keep controls visible in non-fullscreen mode without affecting embedded media blocks.
- **Completed Playback Settings**: Loop segment repeat count, pause after loop, skip opening, and skip ending are now executed natively inside ArtPlayer.

#### 🔧 Improvements & Bug Fixes
- In-player playlist now follows the current media’s folder (skipping redundant directory scans when an explicit episode/queue list exists) and auto-refreshes on sidebar data changes ([#182](https://github.com/mm-o/siyuan-media-player/issues/182)).
- Moved container `ResizeObserver`, capture-phase drag release, `customType` cleanup hooks, and fallback `duration` handling into the ArtPlayer core, removing plugin-side patches and consolidating private global hooks.
- Fixed duplicate player tabs when expanding from mini mode ([#184](https://github.com/mm-o/siyuan-media-player/issues/184)), iOS folder-pick fallback to multi-file selection ([#93](https://github.com/mm-o/siyuan-media-player/issues/93)), and the `hasMore` TypeScript error.

### v2.4.1 Release Notes (2026.12.06)

#### 🐛 Bug Fixes
- Fixed Bilibili videos that refused to start at all (`播放失败: NotSupportedError: Failed to load because no supported source was found.` in the console). Bilibili answers some media URLs with a 302 to a PCDN node, and SiYuan's private plugin proxy drops `Referer` on every redirect hop; without a Bilibili referer the PCDN node answers 403, dash.js never gets the audio initialization segment, and the whole MediaSource fails. The kernel now resolves the hop to its final address before building the MPD (10-minute cache), so the proxy never has to follow a redirect.
- Fixed “Load more” never appearing when paging Bilibili directories: the kernel used to attach `hasMore` to an array, and JSON serialization drops custom properties on arrays. The directory endpoint now returns `{ items, hasMore }` and the client accepts both shapes.
- Fixed the quality list ending up with no default entry when the first quality has no AVC track; the first genuinely playable quality is selected now.
- Fixed live-stream URLs and the `durl` fallback skipping redirect resolution, which could also answer 403.

#### 🔧 Improvements
- The Bilibili kernel is regrouped by responsibility: one request pipeline (`request → fetchText / fetchJson / fetchBytes`), one shared sorted-query signature for WBI and TV login, and routing that reuses the `server/common` request helpers. The 12 files under `src/kernel/internal/bilibili` are about 8% shorter (`playback.js` 410 → 300 lines).
- Each generated MPD track now carries only its resolved `<BaseURL>` (dash.js only reads the first one, and unresolved backups are guaranteed 403s), shrinking a manifest from ~6.3 KB to 2.6 KB.
- The MPD cache lives for 30 minutes instead of 2, so switching quality or replaying no longer hits an expired manifest and “no supported source”.
- Episode and media endpoints reuse the video info already fetched during path resolution, removing one `view` request (~140 ms measured).
- The danmaku cache is bounded, so long sessions no longer grow it forever.
- Removed dead code and duplication: the unused `fetchVideoShot` / `videoShot`, five never-called API endpoints, the CDN sorting heuristics, the duplicated path parser on the client side, the duplicated login signature builder, and the duplicated favorite form post.

#### 📖 Usage
- This release is fixes and internal refactoring only — nothing in the UI or workflow changes, and no Bilibili re-login is needed.
- If playback still fails after upgrading, re-run the Bilibili connection check in the plugin settings and try again; attach the full console error if it persists.

### v2.4.0 Release Notes (2026.11.26)

#### ✨ New Features
- Favorites are now a first-class storage section: a favorite keeps only the media reference plus the minimum display fields (reference, time, title, type, cover, duration), and its identity is derived from that reference, so the same video favorited from different entries stays a single record (one record dropped from ~15 fields to at most 6).
- Renaming is available on the playlist panel for both folders and files: pick “Rename” and edit the name in place; renaming a folder also moves every child path, so playback, favorites and history keep resolving.

#### 🔧 Improvements
- Favorites survive restarts: writes are validated and retried, a failed or corrupt file is never overwritten with empty data, and only a genuinely empty storage directory triggers first-run initialization.
- Multiple windows no longer clobber each other: favorites merge with the file on disk per key before saving instead of rewriting the whole list from a stale copy.
- Existing favorites are migrated automatically on first start into the new reference-only format; the `playlist.json` file name is unchanged, no manual migration needed.
- The storage read/write contract is unified: reads report `ok / missing / invalid`, writes return a real boolean, and every unsafe URL decode (Siyuan Cloud / TVBox references, TVBox paths, AI-summary file paths) now goes through one safe decoder.

#### 🐛 Bug Fixes
- Fixed imports that did nothing when a file name contains `%` (e.g. `提速99%的学习纯音…mp4`): raw Electron file-system paths are no longer passed to `decodeURI()`, only `file://` URLs are decoded, and import failures now show a message instead of failing silently.
- Fixed “Rename” doing nothing for folders in the playlist panel (it wrote the old name back) and fixed files inside a folder having no rename entry at all.
- Fixed renamed media still displaying its old title, and fixed a corrupted or unreadable storage file wiping favorites, library and history.

### v2.3.8 Release Notes (2026.11.25)

#### ✨ New Features
- Media block review points now bind to exported blocks: timestamps, loop segments, and screenshots remember the exported block ID; editing the time, end time, or annotation updates the document block, and deleting a point removes its exported block.
- Added the “Auto export media block” setting (Settings → Notes & Insert, off by default): recording a review point writes and binds it automatically, and later edits stay in sync.

#### 🔧 Improvements
- Exports are inserted one block per point; prepend modes insert in reverse so the document keeps the review-list order.
- Editing an exported point replaces the block in place, preventing callouts/quotes from nesting on every update.
- When the cursor or anchor is unavailable, exports fall back to the end of the document instead of failing.
- Bindings live in an invisible trailing comment on each review line, so reordering or editing times keeps them intact.

#### 🐛 Bug Fixes
- Screenshots are basic functionality again: player screenshots, media block screenshots, and screenshot format/quality settings no longer require a membership.

### v2.3.7 Release Notes (2026.11.18)

#### 🐛 Bug Fixes
- Fixed TTVV sites opening with empty categories and lists: the kernel now requests CMS endpoints through SiYuan's network proxy (`/api/network/forwardProxy`) instead of fetching absolute URLs directly.
- Fixed TTVV being misrouted to Siyuan Cloud as a legacy cloud source, which produced `siyuanCloudLink: file not found`; TVBox paths no longer get a `legacy:tvbox:` prefix, restoring sites, categories, details, and playback.
- Fixed `tvbox://` navigation pseudo-links being treated as resolved URLs; history and favorites entries resolve again and keep the selected episode.
- Fixed the missing Siyuan Cloud hint popping up every time a panel opened: it now appears at most once per plugin version, and a failed manual cloud entry no longer shows two messages.

### v2.3.6 Release Notes (2026.11.17)

#### ✨ New Features
- Media blocks can switch between side-by-side and stacked layouts manually; the stacked layout gives the video the full width, while narrow containers and image blocks still switch automatically.
- Added a draggable splitter between the video and the review list to adjust the list width.
- Review entries can now change their time and annotation text; loop segments can also change the end time, and entries are re-sorted afterwards.
- Manual timestamps now use the same inline editor (a single “Add timestamp” row at the end of the list) instead of a separate composer panel, and rows support a right-click menu.
- All media block buttons, menus, placeholders and empty states now use the plugin i18n (zh/en); review points no longer generate a “Timestamp + time” title — the title holds only the user's annotation.
- The player and the review list no longer have a blank column between them; the divider line itself is the drag handle for resizing.
- Cloud media blocks now show a cover: the source thumbnail is cached as a local asset on insert, and blocks inserted earlier fall back to the source thumbnail when rendered.
- Text blocks carrying timestamp attributes get a “Convert to Sibo media block” entry in the block menu, which rebuilds the Markdown timestamp link in place as a media block and keeps that point; legacy `custom-media="timestamp"` blocks are supported too. Media blocks with at most one review point can convert back with “Convert to timestamp link”, restoring the standard timestamp attribute.
- Review points without an annotation show a “Timestamp + time” placeholder, while the editor still edits only the annotation itself.

#### 🔧 Improvements
- Removed the container sniffing logic from the player. Media type is provided by the media source, and the player only selects the playback method by type.
- Reorganized the media block toolbar: rewind 10s, play/pause, and forward 10s now sit around the play button, the loop button moved left of the timestamp button, and the export button uses a new icon.
- The play/pause icon now follows the playback state, and review-list header tooltips point upward.
- New timestamps and screenshots now scroll into view and keep the list position instead of jumping back to the top.
- Screenshots behave like timestamps: recording creates the entry directly without opening an edit form; in the review list the note now shows as a tooltip on the image, and exports always include the timestamp with the note kept in the image alt text.
- Trimmed the media block Markdown: the media link is written once in a readable form (CJK and emoji preserved), the metadata no longer repeats the same link and title, and review entries use a compact “time + note + screenshot” form.
- Faster first play: cloud files no longer read their metadata twice, and the main player starts playback before building the playlist tree.

#### 🐛 Bug Fixes
- Fixed some Baidu Netdisk `.flv` media that failed to play: the player now uses the real media type (`media_type`) returned by Siyuan Cloud instead of guessing from the file extension.
- Fixed the statistics timer not being cleared after an FLV / MPEG-TS playback error, which flooded the console with repeated `currentURL` errors.
- Fixed Baidu Netdisk MPEG-TS videos where the progress bar was unseekable, hover time stayed at 0, and timestamp jumps returned to 0:00. Duration and file size from the media source are now passed to mpegts.js / flv.js so the total duration is known and seeking works.
- Fixed progress-bar dragging inside media blocks being treated as a block drag by the editor, so seeking and fast-forward work normally.
- Fixed the progress bar still following the cursor after the mouse button was released, which made a drag impossible to end: the SiYuan editor swallows `mouseup` in the capture phase, so the player's drag state never reset. The release event is now dispatched to the player from the capture phase, which also covers dragging outside the window, a dialog stealing focus, and touch cancellation.
- Fixed the splitter between the video and the review list reacting outside its own area: dragging below the list, even near the play button, used to resize it, and now only the divider between those two regions is draggable.
- Fixed screenshot thumbnails opening a broken `file:///assets/...` URL; previews now use the SiYuan asset address, and clicking a thumbnail opens the image viewer.
- Fixed timestamp attributes not being written.
- Fixed the subtitle settings panel staying open after the pointer leaves; it now opens on hover and hides on leave, matching the danmaku panel. The ArtPlayer dependency is updated to the latest `siyuan-artplayer-5.2.1-base` commit.

#### 📖 Usage
- Drag the splitter between the video and the review list to resize the list; the width is kept for the current session.
- Click a screenshot thumbnail to open the image viewer; clicking a time or the row still seeks.
- Use “More → Edit Time and Annotation” on an entry to add or update a screenshot annotation.

### v2.3.0 Release Notes (2026.11.02)

#### ✨ New Features
- Added work-link resolution and playback for Douyin, Kuaishou, Weibo, Xiaohongshu, and AcFun.
- Added support for Pixiv static illustrations, multipage works, and ugoira animations, with galleries and animations displayed in the image viewer.
- Integrated the new platforms into URL entry, library imports, playlists, favorites, history, and slash-command media blocks; work links can also be extracted from share text.
- Added Xiaohongshu and Pixiv Cookie settings and renamed “Cloud Accounts” to “Account Credentials” (账号凭证).

#### 🔧 Improvements and Fixes
- Restored the playback-speed toggle shortcut, which switches between the configured shortcut speed (3× by default) and normal speed.
- Improved playback, opening, link copying, and source replacement in media blocks; images and animations use the image viewer, with inapplicable video timestamp and screenshot actions hidden.
- Fixed note-data and video-URL extraction on some Xiaohongshu pages, with distinct messages for rejected Cookies, login redirects, security verification, and restricted works.
- Resolve temporary URLs again when replaying social-platform works to avoid reusing expired playback proxy links.
- Improved on-demand gallery loading, current-image selection, and animation resource cleanup to reduce unnecessary requests and memory usage.
- Unified media references and persistence, fixing potentially empty media identifiers in favorites, history, and other entry points.
- Improved document insertion for timestamps, screenshots, and review entries, and standardized interface tooltip styling and placement.
- Consolidated duplicate source configuration and request handling, and improved type declarations to reduce duplication and maintenance costs.

#### 📖 Usage
- Add work links to a playlist or the media library, or type `/思播` or a platform name, select “Insert SiMedia Block,” and paste the link.
- Xiaohongshu requires a full Cookie in “Account Credentials” and a work-sharing link containing `xsec_token`; configure a Pixiv Cookie according to the work's access requirements.
- Xiaohongshu Cookies and sharing-link access tokens can become invalid; no fixed validity period has been confirmed. If a login redirect or rejected Cookie is reported, sign in again in your browser and update the full Cookie under “Account Credentials → Xiaohongshu.” Retry the original link first; if the work is still reported as restricted or the link as invalid, copy a new complete sharing link.
- Douyin browser resolution is available only on SiYuan Desktop; work permissions, platform verification, and login status may still affect resolution.

### v2.2.0 Release Notes (2026.10.25)

#### ✨ New: SiMedia block
- Type `/media` or `/思播` in a document to choose media from the library, favorites, or history, or paste a URL with an optional title. The inserted block supports inline playback.
- Click the poster or play button to play inline. Expand the title to replace the media source and choose whether to keep existing review points.
- Record timestamps, loop segments, and screenshots in the review list, or add a timestamp manually. Click a time to seek to that position.
- Rename, copy, export, or delete individual entries, and export the full review list into the current document.

### v2.1.0 Release Notes (2026.10.22)

- Added the versioned third-party Integration API v1 at `window.siyuanMediaPlayer.integration`, with protocol, version, and capability discovery and grouped playback, media, navigation, action, and settings APIs; see the [Playback Integration API v1](https://github.com/mm-o/siyuan-media-player/blob/main/PLAYBACK_INTEGRATION_API_V1.md).
- Added standard playback-state events and effective playback-duration queries. Duration counts only while playback is active and the host document is visible, splits across local dates, and uses stable media identifiers without exposing titles or paths.
- Migrated internal player calls to the grouped API while keeping existing top-level methods and `controller` as compatibility entry points.
- Improved membership-cache refresh and QR binding: retain still-valid cached entitlements during temporary service failures, clear them only after the server confirms no entitlement, and show a clear QR-expired message.
- Deduplicated daily usage reports per account, including concurrent requests, and added a failure retry interval.
- Fixed the free tier being incorrectly treated as valid membership.

### v2.0.9 Release Notes (2026.10.13)

- Fixed FLV files missing from cloud-drive lists in SiMedia.
- Fixed FLV playback failures caused by losing the media type when cloud playback URLs have no file extension.
- Unified format detection for local imports, cloud-drive lists, media links, and playback, including uppercase extensions, signed URLs, and URL encoding.
- Reused media-type and subtitle detection rules and shared the FLV/MPEG-TS adapter lifecycle to reduce duplication and maintenance.

### v2.0.8 Release Notes

- Fixed legacy cloud links that use file IDs instead of paths.
- Fixed cloud media links being converted to temporary service paths.
- Fixed percent-encoded SiYuan Cloud links being difficult to read or recognize.

### v2.0.7 Release Notes

- Added the quick-note window with streamlined interaction, state restoration, and player integration.
- Added embedded lyric display for FLAC music.
- Added playback support for FLV, MPEG-TS (TS/M2TS), and WebM formats.
- Fixed garbled video titles displayed at the top of the player.

### v2.0.5 Release Notes (2026.9.24)

- Changed the authorization method to QR-code authorization.
- Optimized storage logic to avoid unnecessary writes.
- Fixed timestamp links for external and mapped drives failing to resume playback.
- Improved timestamp URL encoding so Chinese and other readable characters are preserved.

### v2.0.4 Release Notes (2026.9.11)

- Fixed ArtPlayer Dock favorites not being saved or removed correctly.
- Added “Clear Favorites” to both the ArtPlayer Dock and the plugin playlist sidebar.
- Playlist, favorites, and history continue to use the same persisted data set.
- Updated the ArtPlayer dependency to the fixed remote commit.

### v2.0.2 Release Notes (2026.9.10)

#### Maintenance
- Updated the package manifest and preview assets to satisfy the SiYuan community bazaar requirements.
- Removed the obsolete standalone `proxy/` directory; playback proxying is now provided by the SiYuan kernel.

#### Important Changes
- **Complete player upgrade**: Reworked the player and controls on top of ArtPlayer for a more consistent playback, playlist, subtitle, and danmaku experience.
- **Cloud-drive change**: Removed the legacy built-in cloud drives and now integrates Siyuan Cloud; Bilibili and TTVV playback also work on mobile and Docker through the SiYuan kernel.
- **Focused scope**: Streamlined the plugin around audio, video, images, site media, and note integration.

#### New Features
- **Siyuan Cloud browsing and playback**: Added the `siyuan-cloud://` source for browsing files, playing audio/video, previewing images, creating folders, renaming, deleting, writing text, and searching.
- **Bilibili and TTVV playback**: Added login, search, episodes, favorites, history, comments, danmaku, and quality switching.
- **Siyuan Cloud integration**: Linked the media library directly with Siyuan Cloud for more stable playback, including on mobile and Docker.
- **Readable cloud links**: Cloud path links remain readable and avoid percent-encoded paths that are difficult to recognize.
- **Enhanced player features**: Added native playlists, danmaku controls, subtitle panel and mounting, richer video details, 600% volume, more speed options, screenshots, and loop segments.

#### Improvements
- **Faster Bilibili playback**: Significantly optimized playback resolution, DASH buffering, and media caching so the first segment enters playback sooner; subtitles and danmaku load asynchronously on demand to shorten first-play wait time.
- **More stable playback**: Fixed duplicate resume seeks that caused black screens and second buffering, unified the playback chain, and removed debug code.
- **Unified playback resolution**: Player playback, document links, episode switching, and quality loading now share one source-identification and resolution path.
- **More reliable history and resume**: Increased history capacity to 100 items and preserved `ref`, `refKey`, `originalUrl`, and compatibility aliases to reduce duplicate or misplaced resume entries.
- **Cleaner media library and search**: Simplified root entries and unified MediaRef-based deduplication across search, favorites, AI summaries, recursive folders, and detail views.
- **Unified lists and sources**: Media List, Playlist, favorites, history, and all sources now share consistent browsing and playback behavior.

#### Bug Fixes
- Fixed incomplete playback objects restored from history by preserving media IDs, source references, original URLs, and progress.
- Fixed incorrect SiYuan workspace path detection for local paths, `file://`, `/public/`, `/assets/`, and `/data/`.
- Fixed playlist and media-list synchronization after account creation, QR login, refresh, and deletion.
- Fixed excessive progress writes with throttling and forced persistence on pause and playback end.
- Fixed the subtitle-candidate entry by reading explicit/local sidecar subtitles and scanning cloud subtitles in the same directory.

#### Cleanup
- Removed legacy multi-cloud, Bilibili, TVBox, WebDAV proxy, PDF, Douban frontend, and YAML i18n implementations.
- Moved third-party reference sources out of the repository and documented them in `docs/参考源码位置.md` to reduce repository size and search noise.

### v1.3.0 Release Notes (2026.6.3)

#### New Features
- **Fine-tune timestamps**: Added a timestamp fine-tuning command with direct time editing, `-1s` / `+1s` adjustments, jump preview, and editable Markdown link text before insertion.
- **Frame stepping**: Added previous-frame and next-frame commands with shortcut support and in-player operation hints.
- **Note group management**: Added group management in the notes sidebar, with support for creating groups and adding or browsing linked documents by group.
- **Temporary loop count**: Added a temporary loop count in the player settings panel, letting the current video loop a specified number of times until the media changes.
- **Copy all links from playlist folders**: Playlist folders can now copy all media links recursively [#174](https://github.com/mm-o/siyuan-media-player/issues/174).

#### Improvements
- **Baidu Netdisk playback chain**: Baidu Netdisk videos now use the `crack_video` download API by default for a more stable playback path.
- **Media note binding**: After creating or reusing a media note, it is automatically bound to the current media and the notes sidebar is refreshed.
- **On-demand cover handling**: Media-note cover processing now runs only when the template includes `{{封面}}`.
- **Unified document tree structure**: Unified document-tree structures across Playlist, AI Assistant, Notes, and Settings, improving indentation, collapse behavior, and native list styling.
- **Notes sidebar add entry**: Merged document search and group creation into the add menu while keeping the current search keyword.
- **Notes group layout**: Default and custom groups are now shown at the same level and reuse SiYuan document-tree styling.

#### Bug Fixes
- **Baidu Netdisk playback**: Fixed Baidu Netdisk video playback failures and stuttering.
- **115 playback and account refresh**: Fixed issues with playback request headers, form proxying, and account-refresh persistence for 115.
- **OneDrive account refresh**: Fixed account refresh, auth-header, and token persistence issues that could incorrectly mark OneDrive accounts as expired.
- **Cloud-account deletion refresh**: Fixed playlist cloud folders not refreshing after the corresponding cloud account was removed.
- **Media note cover source**: Fixed media notes incorrectly using the current screenshot as the cover. Covers now prefer media `cover` / `thumbnail`, and local public covers are written as relative paths.
- **Network video cover persistence**: Fixed Bilibili and other network-video covers being written as remote image URLs; they are now saved to assets before being written into media notes.
- **Action hint overlap**: Fixed action-button hints in the notes sidebar and playlist being covered by upper elements.
- **Unpinned Dock panel switching**: Fixed Favorites / History switching from the playlist bottom bar hiding the panel when the Dock is not pinned.
- **Player scrollbar in some themes**: Fixed an unwanted scrollbar on the right side of the player in some themes [#175](https://github.com/mm-o/siyuan-media-player/issues/175).
- **ArtPlayer hint style leakage**: Fixed ArtPlayer hint styles leaking into SiYuan slash-command popups, which could make the popup transparent, misplaced, or incomplete.

### v1.2.7 Release Notes (2026.5.6)
#### New Features
- **Load more in playlists**: Added a unified load-more action for playlists so paged sources such as TTVV and BBLL can continue loading additional items inline.

#### Improvements
- **Episode entry flow cleanup**: Further consolidated episode playback entry points across media lists, playlists, and the player info panel so they share the same queue and episode-switching pipeline.
- **Media list pagination interaction**: Reworked media-list pagination into direct load-more interaction to reduce page switching and keep browsing more continuous.
- **Instant play response**: Reduced the gap between clicking an item and opening playback so player launch and loading feedback feel more immediate.
- **Unified cloud refresh state updates**: Unified post-refresh account state sync and persistence across cloud drives to reduce false expiry detection and repeated refresh attempts.
- **Further driver format unification**: Continued aligning config fields, expiry checks, and error-message formatting across cloud-drive drivers to reduce special cases and duplicated logic.

#### Bug Fixes
- **Incomplete favorite / history media info**: Fixed favorite and history items not being rehydrated with complete playable metadata, avoiding incomplete details in panels, editing flows, or later playback.
- **Lost queue context after episode click**: Fixed missing queue context inheritance when clicking episodes / multi-part items from the player info panel, media list, or playlist.
- **Bilibili episode selection mismatch**: Fixed incorrect highlight, selection, and episode recognition when reused BBLL episode items carried stale state.
- **Baidu Netdisk playback failure**: Fixed Baidu Netdisk playback failures caused by unstable proxy routing or stream selection in some scenarios, while also restoring deferred quality loading and cache reuse for more stable follow-up switching.

### v1.2.6 Release Notes (2026.5.2)

#### New Features
- **Previous / next switching inside episode lists**: Added direct previous-episode and next-episode switching within episode-list context to reduce back-and-forth operations between the list and the player.
- **Episode index in player title**: The player title now shows the current episode / index so it is easier to confirm position when playing multi-episode media.

#### Improvements
- **Config storage cleanup**: Refined configuration persistence and read/write flow to improve stability and overall smoothness during settings synchronization.

#### Bug Fixes
- **Cloud-drive timestamp link corruption**: Fixed timestamp links generated from custom-protocol cloud resources such as Baidu Netdisk, Aliyun Drive, Quark, WebDAV, OpenList, OneDrive, 115, 123 Pan, and S3, preventing malformed results like `null/...` or missing protocols.
- **Preferred quality application mismatch**: Fixed cases where the preferred quality setting was not correctly applied on sources such as Bilibili and Baidu Netdisk. Quality selection is now unified before playback, preventing Bilibili from incorrectly choosing `1080P` when `720P` is preferred, while also correcting Baidu Netdisk quality ordering.
- **macOS local file playback proxy regression**: Fixed local macOS media paths being incorrectly converted into `127.0.0.1` proxy URLs during playback. Native local files now consistently keep the required `file:///...` form.
- **BBLL favorite write failure**: Fixed cases where BBLL media could fail to be added into favorites.
- **Incomplete BBLL favorite display**: Fixed incomplete metadata display for BBLL favorites in media lists.
- **License restore proxy failure**: Fixed proxy request failures during license restore / activation flows.

### v1.2.5 Release Notes (2026.4.22)

#### New Features
- **Unified episode / page expansion**: Added folder-like expansion and switching for episodes and multi-part videos in media lists, playlists, and detail side panels.
- **Episode list in player info panel**: Added episode / page listing inside the player info panel for quicker context and switching.
- **Docker media proxy base URL setting**: Added a configurable Docker media proxy base URL for remote server and container deployments.

#### Improvements
- **Unified episode pipeline**: Consolidated episode data flow across lists, side panels, and player info to reduce repeated branching and keep behavior consistent.
- **Lean playback and list handling**: Further simplified playlist, media list, and driver-side episode handling by reusing existing folder-style expansion logic.
- **Membership and account display cleanup**: Improved membership activation plus Bilibili account login and display behavior.
- **New-tab interaction cleanup**: Improved the right-click open-in-new-tab behavior when the media list is disabled.

#### Bug Fixes
- **Media click not opening player**: Fixed media items in resource lists failing to open the player.
- **Wrong episode playback target**: Fixed episode / page clicks in media lists, playlists, and the info panel starting from the first item instead of the selected one.
- **Current-playing highlight mismatch**: Fixed incorrect highlighting of the current episode / page in the player info panel.
- **Detail side panel freeze**: Fixed freezes when opening the detail side panel with episode / page data.
- **Title and link text garbling**: Fixed garbled media titles, timestamp links, and anchor text.
- **SiYuan timestamp host leakage**: Fixed SiYuan media timestamp links incorrectly carrying `127.0.0.1`.
- **BiliBite summary export and display**: Fixed BiliBite summary export and display issues.

### v1.2.4 Release Notes (2026.4.21)

#### New Features
- **BiliBite summary export to document**: Added direct export of BiliBite summaries into documents.
- **One-click player summary button**: Added a summary button in the player to trigger a summary for the current media.
- **Standalone Docker media proxy**: Added a standalone Docker media proxy for BBLL, Baidu Netdisk, Aliyun Drive, and WebDAV resources that need special headers, `Range` handling, or `m3u8` rewriting.

#### Improvements
- **Insert and export flow cleanup**: Cleaned up insert, copy, and export logic to keep summary and note handling consistent.
- **Unified proxy pipeline**: Unified player, driver, and media URL handling to reduce repeated branching and keep proxy entry points centralized.
- **Clearer desktop / Docker split**: Desktop continues to use the built-in local proxy, while Docker and mobile use the standalone proxy service.
- **Faster Baidu startup playback**: Optimized Baidu playback startup to prefer directly playable URLs and reduce `pending` delays.
- **Driver and proxy code cleanup**: Removed redundant wrappers, duplicate checks, and unused exports to simplify the proxy layer.

#### Bug Fixes
- **Single-image insert failure**: Fixed failures when inserting a single image.
- **Multi-device sync config loss**: Fixed possible config loss during multi-device synchronization.
- **Docker BBLL playback**: Fixed BBLL playback failures in Docker environments.
- **Baidu Netdisk playback stability**: Fixed slow startup and unstable default stream selection for Baidu Netdisk in some environments.
- **WebDAV / Jianguoyun playback chain**: Fixed authentication and media chunk handling for external WebDAV proxying.
- **Desktop local proxy restore**: Fixed desktop playback still pointing to `16810` after the external proxy service was turned off.

### v1.1.8 Release Notes (2026.4.19)

#### New Features
- **TTVV detail integration with Douban**: Added Douban metadata support in TTVV detail pages so richer film and series information can be viewed directly inside the player.
- **Media-detail copy/export enhancement**: Added new media detail copy and export options, with support for database-bound export to make media cataloging easier.

#### Improvements
- **Further playback-chain simplification**: Removed several unstable playback methods on other platforms, further simplifying and unifying the playback path.
- **Mobile-entry cleanup**: Removed invalid small-TV entry settings on mobile to reduce meaningless options and UI noise.

#### Bug Fixes
- **Mini-player subtitle mix-up**: Fixed occasional subtitle mix-up issues in the mini player window.
- **Desktop Baidu Netdisk playback**: Fixed an issue where Baidu Netdisk could not play on desktop.
- **Docker BBLL playback**: Fixed an issue where BBLL could not play in Docker environments.

### v1.1.7 Release Notes (2026.4.18)
#### Improvements
- **BBLL public-link unification**: Unified BBLL public-link generation across timestamp copy, assistant export, and link parsing, so copied links no longer expose internal `bilibili://...` protocol paths.
- **Readable timestamp parameter**: Timestamp links now keep `t=00:57` in readable form instead of `%3A`-encoded colons, while older encoded links remain compatible for parsing and jumping.

### v1.1.6 Release Notes (2026.4.18)
#### New Features
- **Player info button enhancement**: The player info button now shows the title, link, and episode / page list directly, and supports switching playback from inside the panel.

#### Improvements
- **Smarter proxy detection**: Media proxy detection now only bypasses proxying for true loopback addresses, avoiding false matches for LAN WebDAV / OpenList sources.

#### Bug Fixes
- **Mobile local playback**: Fixed cases where imported or local media on mobile incorrectly went through the proxy and failed to play.
- **Mac local-link playback**: Fixed absolute Mac paths such as `/Users/...` not being converted to the `file://` protocol, which previously became `http://127.0.0.1/...` and failed to play.
- **SiYuan workspace path detection**: Fixed `/public/`, `/assets/`, `/data/`, and similar workspace paths being mistaken for local files and incorrectly converted to `file://`, which could break playback inside the plugin.
- **Imported-link playback**: Fixed some imported links not being resolved or played correctly by unifying local-path, file-protocol, and playback-resolution handling.
- **BBLL link display**: Fixed BBLL links in player info and media notes showing internal `bilibili://...` or `blob:` URLs, and now consistently output the real BBLL page link.

### v1.1.5 Release Notes (2026.4.17)
#### New Features
- Added a custom player option so you can choose another player for playback.
- **Docker environment support**: Added support for Docker environments. This is currently provisional support, and playback experience still needs further optimization.
- **Initial mobile-page support**: Added initial support for the mobile page. The current experience is still not ideal and will continue to be improved.
- **Mini player refactor**: Added a minimal mini player and moved bottom controls closer to native SiYuan status-bar interaction, with a more compact unified structure and style.

#### Improvements
- **Quark playback optimization**: Reduced unnecessary relays and duplicate loads in the Quark playback chain, significantly improving startup, seeking, and timestamp-jump speed.
- **Multi-drive playback optimization**: Unified playback resolution flow for Aliyun Drive, 123 Pan, 115, OneDrive, and similar drives to reduce duplicate reads and extra waiting.
- **Multi-source loading optimization**: Improved loading flow for Aliyun Drive, Baidu Netdisk, TTVV, BBLL, and other sources to reduce duplicate requests and speed up opening.
- **Proxy flow refactor**: Refactored media proxy logic so normal cross-origin links no longer go through the proxy unless actually needed, making playback lighter and faster overall.
- **SiYuan style alignment**: Reused more of SiYuan's existing card, button, icon, and slider styles in the mini player to reduce custom style code.
- **Playback switching optimization**: Optimized switching between the full player and mini player to reduce repeated parsing and media loading, with background playback preferring pure-audio mode.
- **Player code cleanup**: Further compressed and unified player and mini-player internals by merging repeated methods and state handling.

#### Bug Fixes
- **Sidebar close fix**: Fixed the issue where the top button could not close the sidebar.
- **Local media metadata save fix**: Fixed the issue where edited local-media metadata could not be saved.
- **Slow Quark folder playback**: Fixed the long delay when starting playback from Quark folders, improving video open speed inside folders.
- **Duplicate cloud-drive loading**: Fixed cases where some drives performed an extra directory read or duplicate loading during playback.
- **Redundant subtitle scanning**: Reduced unnecessary subtitle scans during playback to lower extra waiting time.
- **BBLL account detection issue**: Fixed incorrect BBLL account recognition that could break favorites and related features.
- **Mini-player subtitle loading**: Fixed subtitles in the mini player relying on assistant-panel triggers by completing subtitle warmup and auto-attachment flow.
- **Player restore-to-video issue**: Fixed the case where restoring from the mini player back to the full player only showed the cover instead of the video.
- **Background playback display issue**: Fixed leftover playback layers and control icons in background-playback mode so hiding behavior is now more complete.

### v1.1.4 Release Notes (2026.4.12)

#### ✨ New Features
- **📱 Mobile Browsing & Playback**: Added support for browsing and playing media on mobile devices.
- **💬 Subtitle Selection**: Added subtitle selection feature with automatic same-name subtitle loading or manual selection, fully supporting cloud drive subtitles.

#### 🔧 Improvements
- **📋 Media Note Copy Optimization**: Unified copy logic for media notes and screenshots. When cover fetch fails, automatically uses current frame screenshot. Only copies text content (with image references) to avoid compatibility issues from copying images and text simultaneously.
- **📸 Screenshot Enhancement**: Optimized screenshot logic. Pure screenshots directly copy image Blob, while screenshots with timestamps upload images and return text references.
- **🎬 Danmaku State Persistence**: Fixed issue where danmaku would auto-show after seeking when manually closed. Now remembers user's show/hide state.
- **🔄 Danmaku Merge Function**: Player danmaku now supports merging identical content, grouping by time and showing count (e.g., "Danmaku text ×3"), consistent with assistant panel.
- **🏷️ Playlist Icon Display**: Supports displaying SiYuan custom icons (.png) and dynamic icons (api/icon/getDynamicIcon) with fully consistent interaction as standard Emoji.
- **🎛️ Dash.js Config Optimization**: Removed unsupported `fastSwitchEnabled` parameter, simplified config, increased retry count for better playback stability.
- **🔍 Search Box Color Adaptation**: Fixed search text visibility in dark mode by using SiYuan CSS variables for theme adaptation.
- **💻 Mac Local File Playback**: Fixed Mac local file link playback issue by automatically converting local paths to `file://` protocol.
- **🖼️ Cover Save Function**: Fixed cover save failure during media import. Now automatically creates directory and saves covers to `/public/siyuan-media-player/covers/`.
- **🎯 Codec Warning Optimization**: For unsupported codecs (H.265/HEVC, AV1, VP9), only shows warning on actual playback failure to avoid false positives.

#### 🐛 Bug Fixes
- **🔐 Quark Login Fix**: Fixed missing QR code button in Quark login.
- **📂 Media List Fix**: Fixed import error caused by undefined `selectFiles` and `selectFolder`.
- **🌐 SiYuan Resource Path**: Fixed local path conversion logic affecting SiYuan resource paths (`/assets/`, `/data/`, `/public/`, etc.).
- **🎬 Danmaku Reload Fix**: Fixed danmaku reloading issue when clicking to seek in subtitle or danmaku panel.

### v1.1.3 Release Notes (2026.4.9)

#### Improvements
- **New-window playback flow**: Switched new-window opening to the native SiYuan window chain, avoiding duplicate player mounts, making startup faster, and fixing incorrect playback-parameter delivery.
- **New-window document insertion**: Timestamp, screenshot, and loop-clip insertion now bridges back to the main window when inserting into the current document, so editor resolution stays stable.
- **Cloud playback optimization**: Unified direct-link optimization and proxy warmup for WebDAV, Quark, Baidu Netdisk, Aliyun Drive, OpenList, OneDrive, 123 Pan, 115, S3, and similar remote media sources.
- **Streaming engine enhancement**: Tuned DASH, HLS, and FLV buffering, retry, and recovery strategy for better Bilibili, cloud-drive, and large-file playback stability.
- **TVBox source strategy**: Added unified media-type detection for TVBox lines, with better mpd / m3u8 / flv matching.
- **Dead-code cleanup**: Removed the unused legacy GPU / hardware-decode detection code.

#### Bug Fixes
- **New-window double audio**: Fixed the case where audio started early or played twice before the video finished loading in a new window.
- **Insertion target lookup**: Fixed failures when inserting timestamps, screenshots, or loop clips from a new window into the active document.

### v1.1.2 Release Notes (2026.4.6)

#### ✨ New Features
- **🔍 Media List Search**: Added unified multi-source search for local media, BBLL, TTVV, cloud drives, and more.
- **📺 BBLL Triple Action**: Added like, coin, and favorite actions, with support for choosing favorite folders.
- **💬 BBLL Comment Assistant**: Added comment loading, reply expansion, emoji display, right-click copy, and subtitle language switching.
- **🔄 TTVV Refresh Button**: Added a reload entry for the current page.
- **📝 Sidebar Description**: Added a description card in the side panel.
- **📄 TTVV Detail Enhancement**: Added more detail fields and episode display.
- **🔗 Copy Link**: Added direct link copying without time parameters.
- **📂 Open File Location**: Local media now supports opening its file location directly.
- **📚 BBLL Category Expansion**: Added Bangumi and Film/TV categories with matching search support.
- **🎛️ BBLL Filter Browsing**: Added filter-based browsing for Bangumi and Film/TV.
- **ℹ️ Playlist Detail Panel**: Added a detail panel to show more item information.
- **✏️ Favorites Management**: Added rename and delete support for favorite items and folders.
- **🗑️ History Management**: Added single-item delete and clear-all support.

#### 🔧 Improvements
- **📝 Media Note Display**: Improved available field rendering in media notes.
- **🎬 TTVV Default Playback**: Optimized default playback to prefer m3u8.
- **🎵 BBLL Playback Method**: Switched to merged Dash stream playback for better stability and smoother high-quality playback.
- **🧭 Import Logic Optimization**: Improved compatibility with more system path formats.
- **🗂️ Default Media Library Adjustment**: Changed default folders to Videos, Music, and Images.
- **📁 Playlist Add Flow Optimization**: Improved the logic and UI template for creating new folders.
- **📌 Unified Insert Logic**: Unified insert behavior for media notes, timestamps, loop clips, and screenshots, with remembered target document support.

#### 🐛 Bug Fixes
- **📝 Subtitles and Summary**: Fixed cases where BBLL subtitles, danmaku, and AI summary were not displayed.
- **🧩 TTVV Pagination**: Fixed page switching not working correctly.
- **📸 Baidu Netdisk Screenshot**: Fixed screenshot failures.
- **🧾 Media Note Template**: Fixed incorrect field replacement and mixed content in note templates.
- **📋 Clipboard Copy**: Fixed media note copy-to-clipboard failures.
- **📂 Media List Collapse**: Fixed folders and media items collapsing automatically.
- **🕘 History Playback**: Fixed playback errors for history items in playlists.
- **📚 Document Selection**: Fixed inability to select notebooks and documents.
- **🔗 URL Import**: Fixed URL import not being added correctly.
- **🎥 BBLL Playback**: Fixed some Bilibili videos failing to play.

### v1.1.1 (2026.4.5)

- Fixed picture-in-picture, web fullscreen, and fullscreen not working, and made them mutually exclusive.
- Optimized external script loading for better stability.

### v1.1.0 (2026.4.5)

#### Architecture rewrite
- Full Vue 3 rewrite of the plugin core, major views, state flow, and module boundaries.
- Storage refactor with database-backed management for settings, accounts, history, favorites, resume state, and media records.
- Unified driver layer across local media, BBLL, TTVV, cloud drives, OpenList, and WebDAV.

#### New features
- New media list with clearer separation between browsing and playback.  
  ![Media list](https://simedia-home.745201.xyz/main-ui.png)
- Added 115 support.
- Added OneDrive support.
- Better image preview for local and cloud media.
- Media info management for viewing and editing metadata.  
  ![Multi-drive and media list](https://simedia-home.745201.xyz/multi-drive-view-sort.png)
- Independent window playback.  
  ![Independent windows](https://simedia-home.745201.xyz/multi-window.png)
- Better cursor insertion for timestamps, clips, and media notes.  
  ![Timestamp and media notes](https://simedia-home.745201.xyz/timestamp-insert.png)
- Better OpenList / WebDAV mount support.
- Preferred quality setting, defaulting to 720p.

#### List and UI refactor
- Playlist rewrite with more consistent expand, sync, switch, and state update logic.
- History refactor into a cleaner page-style structure.
- Favorites refactor into the same unified list model.
- Cleaner UI logic with less redundant branching and smoother interactions.

#### Cloud and playback fixes
- Quark rewrite and fixes for auth, media recognition, playback links, timestamp paths, and resume flow.
- Baidu Netdisk improvements for default quality selection and playback/timestamp behavior.
- BBLL fixes for history and post-extraction recommendation issues.
- Proxy playback improvements for better compatibility and stability.

#### Playback improvements
- Resume after restart.
- Resume flow cleanup across player, drivers, and page restore.
- Unified playback behavior for images, audio, video, and PDFs.

#### Fixes
- Fixed blank flashing when entering deeper playlist levels.
- Fixed playlist and media list expand/collapse desync.
- Fixed resume failures after independent-window or new-window playback.
- Fixed player config update errors.
- Fixed some cloud media being recognized only as “other files”.
- Fixed overlong and messy timestamp paths for some media.
- Fixed membership guide links, purchase links, and tooltip display.
- Fixed multiple Chinese copy and interaction-detail issues.

#### Optimizations
- Removed more duplicated logic and patch-style branching.
- Unified driver return structures.
- Simplified some player/list linkage logic.
- Clarified boundaries between document links, timestamps, resume, and proxy playback.

---

## Full Feature List

| Module | Feature | Description |
|--------|---------|-------------|
| Playback sources | Local media | Import, browse, play, and preview local video, audio, image, PDF, and URL-based media |
|  | BBLL | Supports videos, multi-part items, collections, favorites, history, detail fields, and episode side panels; media URLs that Bilibili redirects to a PCDN node are resolved up front, so playback no longer depends on the proxy following a redirect |
|  | TTVV | Supports source browsing, detail parsing, episode switching, and playback |
|  | Cloud drives | Supports Baidu Netdisk, Aliyun Drive, Quark TV / UC / Open, 115, 123 Pan, OneDrive, OpenList, WebDAV, and S3 |
|  | Images and non-video media | Unified entry for images, audio covers, PDFs, and mixed media types |
| Data and storage | Unified database storage | Media library, cloud accounts, playback history, settings, resume positions, and default folders are all stored in one database |
|  | Migration and repair | Built-in table creation, index repair, cleanup, migration, and storage optimization |
|  | Default library bootstrap | Automatically creates Media Library, Videos, Music, BBLL, and related default folders |
| Playlist | Three-page structure | Playlist, Favorites, and History are implemented as three unified pages in the same navigation layer |
|  | Tree navigation | Folder tree browsing with indentation, expand/collapse, and current-item highlighting |
|  | Expand / collapse all | One-click expand all and collapse all |
|  | Top actions | Sorting, adding, and more actions from the header |
|  | Root-level entries | Enter cloud accounts and media directories directly from the playlist page |
|  | Icon management | Local folders support custom icon changes |
|  | Copy all links | Folders can recursively copy links for contained media |
| Favorites | Favorite media | Add local and cloud media into Favorites |
|  | Favorite folders | Add local and cloud folders into Favorites |
|  | Duplicate guard | Prevents duplicated favorite entries |
|  | Dedicated page | Favorites has its own unified page entry |
| History | Recent playback | Automatically records recently played media |
|  | History limit | Keeps the latest 30 history records by default |
|  | Replay from history | Replay history items with saved timing information |
|  | History page | History is exposed as a first-class page beside Playlist and Favorites |
| Media list | Dedicated browsing layer | Media List is separated from Playlist and focuses on browsing, filtering, details, and batch operations |
|  | Breadcrumb navigation | Navigate and jump back through folder path breadcrumbs |
|  | Search | Fast filtering by name and artist |
|  | Folder section | Folder area is shown independently with its own expand/collapse behavior |
|  | Media section | Media area is shown independently with its own expand/collapse behavior |
|  | Subfolder mode | Toggle between current folder only and recursive “include subfolders” mode |
|  | Cloud pagination | Cloud directories support paged browsing and page switching |
| Views and display | Folder views | Grid and list views for folders |
|  | Media views | Grid, waterfall, list, and detail views for media |
|  | Display elements | Toggle name, artist, size, duration, play count, added time, album, year, genre, bitrate, sample rate, codec, and resolution independently |
|  | Persistent column widths | List columns support resize and persistent width saving |
|  | Thumbnails | Unified local and remote thumbnail / cover loading |
| Sorting | Sort fields | Default order, name, added time, last played, play count, and type |
|  | Sort direction | Ascending and descending |
|  | Natural sort | Natural sorting for names, better for mixed numbers and multilingual titles |
| Sidebar and details | Statistics sidebar | Folder and media statistics including totals, played / unplayed, averages, HD count, artist count, album count, and newest added |
|  | Detail sidebar | Cover, title, description, and full metadata display |
|  | Edit sidebar | Local metadata editing and batch save workflows |
|  | Delete confirmation | Single-item and batch delete confirmation |
|  | Add panel | Add URL and create folder from the sidebar |
|  | Import panel | Import files, folders, copy as files, or save as links |
| Media management | Rename | Rename local media, local folders, and cloud items when supported by the driver |
|  | Delete | Local delete, cloud delete, and cascading folder delete |
|  | Create folder | Create folders in local libraries and supported cloud directories |
|  | Add URL | Add direct URL media items manually |
|  | Import local resources | Import files and folders either as copied files or as lightweight links |
|  | Download | Download cloud media to the local desktop environment |
|  | Context menu | Play, detail, favorite, rename, delete, create folder, add URL, open in new tab, download, and more |
| Batch operations | Multi-select | Multi-select, select all, and clear selection |
|  | Batch edit | Save edits across selected items |
|  | Batch delete | Delete multiple selected items together |
|  | Batch import confirmation | Confirm and import selected items from the import list |
| Cloud capabilities | Multi-account | Multiple accounts per provider with grouped display |
|  | Account management | Add, edit, refresh, and remove cloud accounts from Settings |
|  | Auth flows | Password login, QR login, auth-page login, token-based login, and other driver-defined flows |
|  | OpenList / WebDAV | Mount browsing, media recognition, playback, and refresh |
|  | Cloud file operations | Create folder, rename, delete, and download depending on driver capability |
|  | Cache strategy | Directory cache, page cache, and cache invalidation on account changes |
|  | Root mapping | Cloud roots are mapped into unified media nodes inside the library structure |
| Player | Built-in player | ArtPlayer-based unified video and audio playback |
|  | External players | MPV, PotPlayer, VLC, and browser playback |
|  | Open modes | New tab, right tab, bottom tab, and new window |
|  | Multi-instance | Supports both multi-instance and singleton reuse |
|  | Playback queue | Shared previous / next queue across entry points |
|  | Frame stepping | Previous-frame and next-frame commands with shortcut binding support |
|  | Image viewer | Images open in a dedicated preview viewer with queue support |
|  | Audio cover | Audio items support cover display |
|  | HLS / FLV | Supports m3u8 and flv playback |
|  | Separate audio track | Supports standalone audio track loading and switching |
|  | Live flag | Supports runtime live-stream flag forwarding |
| Resume and controls | Resume playback | Resume after close and after restart |
|  | Progress persistence | Saves progress on pause and seek |
|  | Single loop | Loop the current item |
|  | Playlist loop | Loop playback across the queue |
|  | Loop segment | Loop between start and end timestamps |
|  | Temporary loop count | Temporarily set the loop count for the current video, cleared when switching media |
|  | Pause after loop | Stop after clip loop finishes its configured count |
|  | Skip intro / outro | Time-based intro and outro skipping |
|  | Preferred quality | 720P, 1080P, 480P, 360P, and original / auto preference |
| Subtitles | Subtitle visibility | Show / hide subtitles |
|  | Preferred language | Auto-pick subtitle tracks by preferred language |
|  | Subtitle offset | Shift subtitle timing |
|  | Subtitle style | Style, font size, color, background color, and background opacity |
|  | Subtitle loading | Dynamic subtitle loading and setting-panel switching |
| Danmaku | Danmaku toggles | Enable and visibility controls |
|  | Danmaku style | Speed, opacity, font size, color, and display area |
|  | Danmaku modes | Scrolling, top, bottom, and mode filtering |
|  | Danmaku optimization | Anti-overlap, sync speed, heatmap, and max-length filtering |
| Notes and insertion | Timestamp links | Generate and replay timestamped media links |
|  | Timestamp offset | Shift generated timestamps backward or forward |
|  | Fine-tune timestamps | Edit time parameters, nudge by seconds, preview jumps, and adjust Markdown link text |
|  | Loop segment links | Insert repeatable clip segments into notes |
|  | Screenshot insertion | Insert screenshots with or without timestamps |
|  | Insert modes | Insert at cursor, append/prepend block, update current block, prepend/append document, or copy to clipboard |
|  | Media note creation | Insert into current doc, create under notebook, create under a target doc, or create in DailyNote |
|  | Note group management | Create groups and add or browse documents linked to the current media by group |
|  | Target selection | Target notebook selection, target doc search, and target doc picking |
| Templates and formats | Template presets | Simple, Callout, and Quote presets |
|  | Link format | Custom link rendering format |
|  | Media note template | Variables for title, time, artist, duration, type, cover, ID, date, timestamp, and more |
|  | Screenshot format | PNG, JPEG, and WebP |
|  | Screenshot quality | JPEG / WebP quality control |
| UI and interaction | Media list toggle | Enable or disable Media List |
|  | Mobile floating button | Optional floating TV-style entry on mobile |
|  | Colorful file tree | Colorized hierarchy styling for plugin trees |
|  | Bordered file tree | Card-like bordered styling for plugin trees |
|  | Unified page structure | Playlist, Favorites, History, and Media List share a unified interaction structure |
| Driver system | Driver registry | All sources and cloud drives are wired through a shared registry |
|  | Driver metadata | Supports field definitions, input types, select options, QR login, auth pages, connection tests, and account descriptions |
|  | Unified upper-layer access | The list layer reads directories, resolves media, and performs file operations through the same driver abstraction |
| License and service | License entry | Official site, purchase entry, and membership authorization |
|  | Tiered capabilities | Membership gates advanced cloud, subtitle, screenshot, and UI customization capabilities |

---

## License Notes

The plugin includes a membership / license system for advanced sources and enhanced features.

- Official site: <https://simedia-home.745201.xyz>
- Purchase method: use the WeChat Mini Program “思源插件助手”.
