# DE-GARD TECH

DE-GARD TECH is an interactive local-first workspace prototype for church media and live presentation planning. It supports both the original browser preview and a Windows Electron desktop shell.

DE-GARD TECH is intended for personal use on one Windows laptop. Projects and imported media are kept locally, and the application does not require an account, telemetry, cloud uploads, or public access.

## Development and validation

- `npm run dev` starts the browser preview using Vite.
- `npm run build` runs TypeScript checks and creates the browser production build.
- `npm run lint` runs Oxlint.
- `npm run desktop` starts Vite and opens the Electron desktop window.
- `npm run desktop:dir` builds the app and prepares an unpacked Windows x64 application in `release`.
- `npm run desktop:package` builds a Windows NSIS installer in `release`.

The Electron shell uses a native Windows frame and application menu. Its renderer runs with context isolation, sandboxing, and Node integration disabled. A narrow preload API provides validated SQLite, native file dialog, project, backup, and window operations.

## Local data

The browser preview continues to use IndexedDB in the current browser profile. The desktop app uses Electron's built-in `node:sqlite` API and stores `nova-media-studio.sqlite` under the legacy NOVA-named user-data directory for compatibility. Neither mode requires an account, a cloud service, or an online database.

The desktop schema includes projects, playlists, playlist items, presentations, slides, media assets, preferences, sessions, song metadata, Bible preferences, application settings, and recent activity. Existing project/playlist interactions are persisted in SQLite; the other domain tables provide a foundation for later stages.

The native project manager supports local project actions and `.nova` project-file import/export. Native full backups use `.novabackup` files and include project data, preferences, settings, and imported media/font assets. Desktop backup and import are limited to 100 MB per asset and 250 MB of combined media per backup. Native restore also accepts the existing browser JSON backup format; browser backups do not contain media binaries, so referenced files may need to be imported again. The user-selected export directory is used as the default location for later native exports.

The browser preview continues to offer its existing JSON backup, which does not include media binaries. Existing browser IndexedDB is not migrated automatically; export its JSON backup and restore that file in the desktop app to bring project data across.

## Audience display

Windows controls the physical display arrangement. Press Windows + P and choose Extend for a separate desktop, then select an available audience display in Settings → Displays & output. Display bounds and work areas are Electron device-independent pixels; physical pixel dimensions are estimates based on the reported scale factor. Electron's display list does not reliably distinguish Duplicate from a single connected screen.

The desktop app remembers the explicitly selected display ID. If it disappears, output closes rather than covering the operator screen, and the saved ID is retained. Reconnect it or select another display; if Windows assigns a different ID, select it again. Output does not reopen automatically. Choosing the primary display is explicit and will cover the operator screen when output is opened; confirm the primary selection again after restarting. The browser workspace cannot open a desktop audience window.

Use **OUTPUT** to open Output Screens. The default configurations are Stage Screen (PROGRAM), Stage Monitor (PROGRAM), NDI Output and Bible Output. Existing saved outputs and source selections are preserved. Assign a connected display to Bible Output and turn it on to show Bible Studio selections. NDI and Congregation Link remain unavailable. **Add output** creates further locally stored screen configurations; ordinary screens can select PROGRAM or PREVIEW, an available display (including the primary display after confirmation), a layout and an optional background colour. Opening a PREVIEW screen requires confirmation because it may be visible to others. A display cannot be used by two open output windows at once. Bible Output is independent of Live Studio PROGRAM and PREVIEW.

Each output card has its own green/grey ON/OFF switch, including cards added later. The switch closes only that output when turned off; its source, display, layout and background are retained, and the latest assigned content is shown when it is reopened. The status shows when a screen is connecting, connected, disconnected or has encountered an error. NDI is unavailable and cannot be switched on. The Audience Output switch in Live Studio and Settings controls the same Stage Screen as its card.

Each physical output's **Full Screen** button opens it on its assigned display or restores fullscreen; **Exit Fullscreen** and Escape leave its window open. **Fullscreen all** acts on outputs that are already on, leaving off outputs off. If a display disconnects, its output closes safely and keeps its assignment; reconnect it and reopen the output manually. The **Background** button offers solid colours, gradients and local Media Centre pictures per output. A Bible scripture retains its own background. Picture backgrounds require their original project and media to remain available.

In Live Studio, use the independent source selectors to browse saved layouts, project message cues, installed Bible translations, saved songs or local media. Selecting content in PREVIEW does not change PROGRAM; selecting content in PROGRAM immediately sends it to the PROGRAM outputs. The Messages source reads saved project cues of type Message; it does not restore the retired dashboard or its overlays. Audio files are shown but cannot be sent through this selector because audience audio output is not implemented. Video starts muted in the Program monitor and audience output; their playback positions are not synchronized.

Selecting a source connects its current feed to that output. Changes selected in Bible, Media, Song or Layout Studio update every output connected to that studio; if both outputs use the same studio, both follow its selections. Browsing the Live Studio source library changes only its chosen destination. If a studio has no current feed, select content there or in the source library; Program retains its previous content until a feed is available. The last Bible Studio selection is restored locally; other current feeds are retained for the active session.

**CUT** takes PREVIEW immediately. Use the arrow beside **TAKE** to choose a local Program transition, then set its direction when applicable and adjust its duration. TAKE sends PREVIEW to PROGRAM with that transition; it does not affect PREVIEW or Bible outputs. CUT can interrupt a running transition. Direct PROGRAM selection or TAKE replaces an active layout takeover. The Layout Studio CLOSE SCREEN action still restores the latest underlying cue when its takeover remains active. OBS mapped scene switching uses OBS's own configured transition; local transition settings animate the local output. Output media may still be loading when a transition begins.

To capture PROGRAM in OBS on Windows, set the Stage Screen source to PROGRAM, select a display and turn the output on. In OBS, add a Window Capture source and select **DE-GARD TECH Stage Screen Output**; keep that capture source visible in the active OBS scene. Verify its preview before broadcasting. The OBS connection indicator reports WebSocket connectivity, not whether OBS is capturing the window. Capture depends on the local OBS and Windows setup and is not automatically configured or verified by the application.

Output configurations and named setups are stored locally and included in application backups. New setups capture each configured output's source, display, layout, background and on/off state; older single-PROGRAM setups remain usable. Applying a setup validates its saved displays and asks before interrupting active output, showing PREVIEW or selecting the primary display. If a saved layout has changed or disappeared, applying the setup restores a separate custom copy rather than overwriting the existing layout. Configured outputs do not open automatically on restart or reconnection. Browser storage is separate and the browser cannot manage desktop windows.

## Layout Studio

Open a project and select **Layout Studio**. Choose a template to apply an editable design; previously opened designs remain in the bottom history during the current session. Select **Save** to store the current named design locally and reopen it under Saved Layouts. Save each design you want to keep across application restarts; unsaved history is session-only.

Add Bible passages from installed translations, song sections from saved songs, editable text, project images and videos, shapes, clocks or timers from the Elements panel. Each Bible layer has its own translation and reference. Imported pictures can also be used as background layers; videos must first be imported into the project's Media Library. Drag panel dividers to resize the shared Templates/Layers dock, the Elements and Properties sections, and the bottom history. Dock sizes last for the current editor session. Drag any of the eight handles to resize an element on the 16:9 canvas; hold Shift to preserve its proportions. Position, alignment and layer-order controls are in the selected element's properties. Guides appear near canvas centers, other elements and equal spacing. In Layers, drag the grip or use the arrow buttons to reorder layers; hide and lock remain available. Undo and redo apply to the current design.

Use the X on a history card to remove it from the strip. Unsaved changes require confirmation before they are discarded; removing a saved design from history does not delete the saved layout, which remains available in Saved Layouts.

**Preview** hides editing handles. In the Windows desktop app, open an output assigned to PROGRAM, then use the red **SHOW ON SCREEN** button to display a snapshot of the layout. Editing does not change the live snapshot; a running timer in the snapshot continues counting down independently. The green **CLOSE SCREEN** button restores the latest normal Live Studio PROGRAM cue, including a cue taken while the layout was showing. A global layout indicator also offers Close outside Layout Studio. If no PROGRAM screen is open, the layout is active but not visible until one opens. Takeover ends when the application exits; output windows do not reopen automatically. An output media failure requests a return to normal PROGRAM.

The Overview, Message Dashboard, Playlists and Service Planner studios have been retired. Their existing local records are not deleted. Message Dashboard overlays no longer appear on Program outputs. The Live Studio cue and slide-deck dock has also been removed; saved project cues remain stored, and message cues can still be browsed through the Messages source.

Bible passages must be installed locally and media must remain in the project; unavailable references and media must be corrected before taking a layout live. Multiple-version templates need the corresponding translations installed and selected. Layouts are included in native desktop backups through local application settings. Browser JSON backups do not include layouts or media binaries. Video layers play muted and loop; playback is not synchronized across outputs. Transparent canvas backgrounds do not make the desktop output window itself transparent. Rotation, grouping and synchronized multi-output video playback are not supported.

## Bible files and reference validation

The bundled sample is partial, not a complete KJV. Use Bible Library → Translation Manager → Import local Bible to select a legally obtained file, review it and confirm. Multiple JSON book files can be selected together. Imports are saved as separate translations; use a different name and abbreviation from the existing sample. The original files are not changed. CSV files must use `book,chapter,verse,text` headers, one verse per line; quote fields containing commas. JSON supports `{ "books": { "John": { "3": [{ "number": 16, "text": "..." }] } } }` or individual `{ "book": "...", "chapters": [{ "chapter": 1, "verses": [{ "verse": 1, "text": "..." }] }] }` book files. USFM and XML parsing supports only subsets of those formats; review the resulting text carefully.

The manager reports actual records and can download a detailed completeness report. COMPLETE means the references match the 1769 KJV scheme of 66 books, 1,189 chapters and 31,102 verses with no missing, duplicate or out-of-scheme references. This is a structural check, not a guarantee of textual accuracy, rights or completeness under other versification schemes. Partial translations remain usable and missing chapters are indicated.

### Stage 7.4 Bible Studio design — search-first

The Bible workspace uses one prominent search for book names, abbreviations, chapter and verse references, and words or phrases in the selected installed translation. As a reference is typed, the closest available passage opens in the Bible preview and dedicated Bible Output; book-only and chapter-only references select the first installed verse. Matching references and scripture text also appear as suggestions. No permanent book directory is shown, and all installed Bible data remains intact.

An embedded Bible Preview Screen displays the current selection, reference, translation and presentation settings using the same scripture renderer as Live Studio. Typing a valid reference, selecting verses or changing formatting automatically updates the dedicated Bible Output, including when its window is closed. Opening that output shows the latest selection from the current application session; switching projects clears it. Clearing a selection retains the last valid Bible output.

The latest valid Bible preview and its formatting are saved locally and restored when returning to Bible Studio or restarting with the same project. Scripture History in the right sidebar records passages and translations, newest first; select an entry to restore it, or delete entries individually or clear the list. An unavailable translation must be restored before its history entries can be opened. Desktop native backups include this state; browser JSON backups do not.

Normal click replaces the selection; Shift selects a range and Ctrl adds or removes individual verses. Use **Add to Playlist** to save the selected verses, translation, styling and background deliberately. Scripture presentation settings are stored locally. Desktop and browser storage are separate; output windows are available only in the desktop app. Bible Output does not change Live Studio PROGRAM or PREVIEW or switch an OBS scene.

Scripture backgrounds can use solid colours, gradients or media imported into the current project. Original media files are not changed. The operator monitors are muted; the video mute setting controls audience audio. Video playback depends on the system's supported codecs and autoplay behavior. A missing project asset must be reselected or reimported, and browser JSON backups do not include media binaries.

The local numbered XML format with `<bible translation="English KJV">`, `<testament name="Old">` or `name="New"`, and numbered `book`, `chapter` and `verse` elements is also supported. Importing it creates a separate translation, preserves the original file and offers to make it the default. The file's SHA-256 digest is stored with the translation to detect repeated imports. The source's rights statement is not independently verified.

Desktop and browser translations are stored independently. An import into desktop SQLite does not install it in the browser's IndexedDB; to use the same local XML in the browser, explicitly import it there through Translation Manager. The installed counts and default apply only to the current workspace.

The verse-count reference was derived from the [Saorsa Industries 1769 KJV dataset](https://github.com/Saorsa-Ind/King-James-Version-1769-JSON-Dataset), whose maintainer dedicates its contributions under CC0 and states that KJV is public domain in the United States. Other jurisdictions may have different rights; confirm applicable rights before using or distributing any text. No complete translation is bundled; installed translations depend on the local workspace.

## Current limitations

Electron and its Windows packaging configuration are present, but production installers are not signed or distributed. Display, media and OBS behavior depends on the connected hardware and supported formats and should be checked on the target workstation.
