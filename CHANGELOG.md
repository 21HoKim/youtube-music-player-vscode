# Changelog

## 1.0.3

- **Item menus**: the site's own menus in the `Compact` view. Click `⋮` (or right-click) on an item in the lists or the queue, or `⋮` beside the title of the song or video playing (right-click on the bottom bar): the menu the site shows for that item comes up, in the same order and the same words.
  - Music: play next, add to queue, remove from queue, save to library, like, and so on. `Go to album` and `Go to artist` open that page as a list (playback goes on).
  - YouTube: add to queue, save to Watch later, and so on. For the video playing, `⋮` gives the buttons under the video (like, dislike, share, save).
  - `Save to playlist` shows your playlists in a VS Code picker. On YouTube, picking a playlist that already has the video (✓) takes it out, as on the site.
  - `Share` copies the link to the clipboard.
  - Report, offline download, credits and entries that need signing in are left out.
- **Shuffle and repeat** (Music and YouTube): shuffle and repeat buttons at both ends of the `Compact` player's buttons. They press the site's own buttons and show the site's state.
  - **On shows**: a dot between the arrows on a gray circle (shuffle on, repeat all); repeat once shows a 1. Off: the plain icon.
  - Each press of repeat goes `Repeat all` → `Repeat once` → `Repeat off`. **Repeat once** plays the current song (or video) one more time, then lets go by itself and the list goes on (the site's repeat-one would loop forever).
  - **Shuffle keeps the song that plays first**: on YouTube Music, turning shuffle on moves the song playing to the top of the queue; only the songs after it are shuffled. Turning shuffle off puts the queue back in its order, as on the site. The queue under the player is read again after a shuffle (it showed the old order).
  - YouTube Music's state comes from the app itself (its player bar's state and its `shuffle-on` mark), so the buttons show what the site does even when changed on the site.
  - YouTube uses the shuffle and repeat of the playlist that plays. With a single video and no playlist, repeat goes all (the video over and over) → once (one more time) → off, and shuffle is unavailable.
  - Command Palette: `Shuffle on/off` and `Repeat (off → all → one)` (bindable to keys).
- **Rows like YouTube Music's** (lists and queue, Music and YouTube): what a click does shows on the picture: ▶ (hover) on songs and videos, `›` on playlists, albums and artists, a speaker on the entry that plays. `⋮` is on the right; the arrow that used to sit there is gone (it pushed the row when `⋮` showed).
- **Like and dislike** (`👍` `👎`): on hover, on songs whose row has like buttons on YouTube Music, and on the queue's entry that plays (Music and YouTube). A song you liked or disliked keeps its mark. Pressed again: taken back.
- **Like from the picture**: hover the cover (or video) in the `Compact` player for a `👍`; click to like, click again to take it back. A liked song keeps the filled `👍` on its picture.
- **Fixed: videos in "Listen again" opened as empty lists** (Music): a video tile (16:9) whose data also points to a page (the channel) was taken for a list, so opening it showed "nothing to show". 0.11.0 fixed the tiles without data; these have data, and the data's page link was trusted first. Now any sign that the item plays wins (its play endpoint, a 16:9 picture, a watch link, a play button for one video), and a click goes to its play button or its watch link, not the title's channel link.
- **Fixed: a list row's `⋮` menu didn't open** (Music): YouTube Music keeps a song row's 👍 👎 inside the row's menu, before its `⋮`, and the first button there was pressed instead of `⋮` — so the menu didn't open ("Couldn't open this item's menu"), and the row's song **may have been given a 👎 or 👍 by mistake**. Now only the menu's own `⋮` is pressed (never a like, dislike or other toggle button). If a menu still doesn't open, the log says why and what was pressed.
- **Fixed: pinned videos in "Listen again" didn't play** (Music): the site's own play button on such a tile does nothing (on YouTube Music too, they play only from their page). If a song hasn't started a few seconds after its play button, it's opened by its page and played there.
- **Fixed: no sound after "Not now"** (Music): when another device takes over, YouTube Music asks "Listen on this device?". After "Not now" (or the other button), the next play here went on without sound. Now that next play loads the song again where it was (a new playback), with sound. The notification also says what each button does: "Switch" plays in VS Code (the other device stops), "Not now" keeps listening on the other device (VS Code stays paused — an account plays on one device at a time).
- **Fixed: the song's length grew near its end** (Music, e.g. 3:21 → 3:51, the bar jumping back): YouTube Music already loads what comes next into the stream and its player's duration grows with it. The song's own length is used now when the player's figure strays from it.
- **Removed the link button** (🔗 in the sidebar's title bar) and its command `Open a Link or Search`: it didn't work well and wasn't needed. YouTube links can still be pasted into the search box.
- **Refresh button** (`↻`, in the sidebar's title bar beside the globe and account icons; also `Refresh` in the Command Palette): loads again what the tab shows. VS Code's progress bar runs under the title while it does.
  - `Page` view: the page loads again (for when it gets slow), and what was playing goes on where it was (the same song or video at the same time, playing if it was). If YouTube Music doesn't bring the song back by itself, it's opened again (the site then builds what plays after it again).
  - `Compact` view: the page the lists come from loads again, then the list and the queue shown are read again. On YouTube that's its own list page, so the video playing isn't touched. On YouTube Music the lists are in the player's page: what was playing goes on where it was, as above.
  - Nothing open: the sidebar reads its state again (it looks again for a browser installed in the meantime).
- **Fixed: the queue jumped when scrolled up** (`Compact`): scrolling down moved it a row or two per wheel notch, but scrolling up could shoot far up. Rows out of view had an estimated height (they weren't drawn), and the browser's own scroll anchoring moved the list on top of the list's own when earlier songs were added above. The queue's rows are now always laid out, and only the list keeps its place when songs are added above, so the wheel moves the same distance both ways.
- **The `Page` view starts smoothly**: once the view's H.264 decoder has been seen holding pictures back, every picture after that (both players, later sessions, also after VS Code updates) starts with VP8 at once, and the page's real scale is used from the first picture. Before, each start went H.264 → laid out again → VP8, with a jump and a few seconds of stutter each time.
- **Opening the first player is quicker**: when the sidebar comes up with nothing open, the player browser starts in the background (no window, a few seconds later), so opening YouTube Music or YouTube only has to load the site. Once per VS Code window; if nothing is opened within 10 minutes, the browser quits again. A browser with nothing in it isn't kept running after VS Code closes, even with `Close with VS Code` off. The log says how long opening took (the window, and the first picture in the view).
- **Fixed: "Save to playlist" in `Compact` said it was done without asking which playlist** (YouTube, signed in): YouTube's "Save to playlist" now loads a "Save to…" sheet of playlists, which wasn't recognised, so the press went to the hidden page and the sheet stayed open there (it showed up in `Page`). It now shows your playlists in the VS Code picker, as on YouTube Music: Watch later is one of them, a playlist that already has the video is marked ✓ (picking it takes the video out), and "New playlist" is left out. Any other entry that brings up such a sheet asks the same way, and a message the site still showed from an earlier action is no longer taken for this one's.
- **Fixed: YouTube's `Page` view cut off at the sides, or not filling the view** (a narrow or a tall sidebar):
  - YouTube's watch page keeps its player at least 427 px wide; in a narrower page it cut off both sides and showed a scroll bar. YouTube's pages are now laid out at least 460 px wide and drawn smaller to fit the view (YouTube Music stays at 320 px).
  - While a page is captured, Chrome draws it with up to twice the pixels (see "the `Page` view jumped as it opened" below), and in a tall view the window's frames went past the size the capture was asked for (3840 × 2400). Those frames come scaled down, so the picture took in empty window beside and under the page: blank space on the right and at the bottom. The capture is now asked for more than any window holds, and the window stays within it; frames that still reach it make the page drawn smaller.
- **Fixed: YouTube Music searches showed no list in `Compact`** ("This page has no list to show here", while `Page` showed the results). Since autumn 2026 YouTube Music's search has no "Songs" or "Videos" sections any more: it shows the top result as a card, then the results one row at a time, all kinds mixed. The `Compact` view only read rows inside sections, so it found none. Now it reads every row in page order, whatever holds it: rows outside a titled section run on as one list.
  - The **top result** is now the first item of the list (it was only a section title before): it plays, or opens if it's an artist, album or playlist, and its `⋮` is its own menu.
  - A chip's search (Songs, Videos, …) still comes as one list, as before.
  - The diagnostics report now says how many lists the `Compact` view gets from the page, and what the page is made of around them (element names only, no text), so a layout the extension doesn't know yet shows up.
- **Fixed: a narrow sidebar (about 170–260 px)**: in English and Japanese the `Compact`/`Page` switch went past the side of the view, so the whole view scrolled sideways; up to 260 px it shows as two icons now (their names in the tooltips). In the queue, the playing song's 👍 👎 took all the room of its title and pushed its `⋮` out of sight; at that width the rows' like buttons are left out (the player's own like and the row's menu are still there).
- Screen readers: the mute button and the bottom bar's play button now say what they do at the moment ("Unmute", "Pause"), not what they said first.
- **Fixed**: switching from `Page` back to `Compact` right as the `Page` picture started was logged as a failed start (`화면 전송 시작 실패: Cannot read properties of undefined (reading 'post')`), and three of those showed an error in the `Page` view. Now it just stops; the picture starts again when `Page` shows.
- **Fixed: the `Page` view jumped as it opened** (going from `Compact` to `Page`: about three times on YouTube Music, also on YouTube). The page was laid out again several times while it came up:
  - While a page is captured, Chrome draws it sharper to fill the size asked of the capture: it multiplies the page's scale by up to 2, in quarter steps, by how much of that size the window fills. Asked 3840 × 2400, a taller window got 1.75 and a shorter one 2 (in a 150% window: 2.625 and 3, which looked like the site was zoomed), so the page's scale changed with the window's size and the window's size with the scale, and each change laid the page out again. The capture is now asked for 8192 × 8192: no window fills half of it, so the factor stays 2, the page is laid out for it once, and frames never come scaled down.
  - The first frames came from the window at its old size (the page cut off), and the encoder was set up for them, then again for the whole page. The capture now waits (up to 1.2 s) for a frame that holds the whole page, and the encoder makes the view's size whatever the frame's pixels, so it isn't set up again when they change.
  - While the page and its window are laid out again (they don't change at the same moment), the view keeps the last picture instead of showing the frames in between.
  - A small change in the page's scale no longer lays it out again (only a change of 30% or more): it only makes the picture a little sharper or softer.
- **Fixed: a tile's `⋮` on YouTube Music's home didn't open right after starting** (`Compact`: "Couldn't open this item's menu"; it worked later, or after a song was opened): YouTube Music makes a tile's menu (in its picture's hover overlay) only when the mouse first comes over it, and the hidden window has no mouse. Now the mouse coming over the tile is acted out (nothing scrolls), and the menu is waited for a moment. YouTube's rows have their menus from the start.
- **Fixed: "Save to playlist" failed** (Music, `Compact`): the picker could list the menu's own entries instead of your playlists (the menu just pressed, still closing or drawn again, was taken for the playlist box), and picking one then failed. A menu is never taken for the playlist box now, nor anything that holds the entry just pressed. Before a menu opens, what an earlier one left on the site (a menu, a playlist box nobody picks from any more, a message) is closed, so nothing old is taken for what the new one brings up.
- **The site's messages are closed once read** (Music and YouTube): after "Save to playlist" (or another entry), the site's message ("Saved to … · Change ✕") stayed on the page and showed up later in the `Page` view. The `Compact` view already says it, so it's closed on the site (by its ✕; "Change" is never pressed). Only the message's own words are read (not its buttons).
- **YouTube's player menu (`⋮` in `Compact`) is the same as its row in the queue** (Watch later, Save to playlist, Share…): like and dislike are the player's own buttons, and "Ask" and the rest are left out. Without a playlist, it has Share and Save (whose box includes Watch later).
- **The unused player closes by itself when both are open**: if YouTube Music and YouTube are both open, the one not playing, not on screen and not used for 15 minutes is closed to free memory and work. The other is left alone, and opening it again brings back where it was (its card says why it closed). With one player open, nothing closes.
- **Sharper `Page` view in a narrow or zoomed-out sidebar**: the page is drawn with up to twice the view's pixels each way (within about 1.6 million pixels) and the encoder brings it down to the view's size, so small text stays legible. VP8 pictures get a higher bitrate (at least 2 Mbps; it never leaves the computer).
- **The diagnostics and the log say which build runs** (its commit and build time), next to the version number, which stays the same between test builds.
- **Fixed: the `Page` view could become very slow** (a picture about every second, well behind the sound). The page sends the next picture only once the view has drawn the last one, and three things could hold that up:
  - The view's video decoder kept several pictures before giving one back (seen with hardware H.264 decoding). When it does, the picture now switches to VP8 by itself.
  - The view drew only at the next animation frame, which can come seldom; it now also draws after at most 50 ms.
  - The page was drawn at twice the resolution, so everything worked on four times the pixels. This was first put down to the site being zoomed in the player browser; it was Chrome drawing a captured page sharper (see "the `Page` view jumped as it opened" above). The page is now laid out for the scale it's captured at, so the picture keeps the size it needs. Zoom gestures and Ctrl/⌘ + `+` `-` `0` over the `Page` view are no longer sent to the page either (they stay VS Code's; a zoomed site would also draw more pixels).
- **Fixed: songs put in with "Play next" or "Add to queue" didn't show in the queue** (`Compact`; they were in the site's queue, as `Page` showed): when the queue was longer and its end was in view, the view took that for "more at the end" and added the last rows again, so a song put in the middle (after the one playing, or before the autoplay songs) never showed and the old last song showed twice. Now the rows shown are read again: unchanged ones stay where they are, and the list is drawn again when songs went in between. Also on YouTube Music, a song already in the queue that was added again was left out (each song was listed once); now it shows each time it's in the queue.
- **YouTube's queue from the right panel**: the watch page can hold more than one playlist panel (one per layout); the one in use (shown, with entries) is read.
- **A bit less work per second on the page**: the song's own length is looked up once per song instead of several times a second, a site menu that opened with nothing usable is closed again, and the diagnostics show how long the page takes to answer (`statusMs`), its size and the queue's length, to find what makes it slow.
- **"Stats for nerds" left out of the item menus**: it opens an overlay on the site's own video, which the `Compact` view doesn't show. The other entries of the song playing (Start mix, Play next, Add to queue, Save to playlist, Add to liked songs, Remove from playlist, Go to album, Share, Pin to Listen again, Close queue) are pressed as on the site.
- **Simplified Chinese**: the extension's screens, messages, commands and settings in Simplified Chinese (简体中文). It follows VS Code when VS Code is in Simplified Chinese, or pick it with the globe icon or the `vscodeYoutube.language` setting (`zh-cn`).
- **README in English first**: Korean, Japanese and Chinese are one click away ([한국어](README.ko.md), [日本語](README.ja.md), [简体中文](README.zh-CN.md)). The feature list is down to the five main features, the extension's description is a short sentence, and this changelog is in English.

- **`Compact` rows: the like button is just an icon** (Music lists, and the queue's playing entry): rows had a box beside the `⋮` that kept room for 👍 and 👎 even while they were hidden, so titles were cut short early. Now the title runs up to the `⋮`, the 👍 sits over its end with no background, and the title fades out under it where the 👍 shows (on hover; a liked song always). Rows have only 👍 now (no 👎).
- **Fixed: opening the player right after VS Code reloaded closed the one that was playing** (`Page` and `Compact`, the player browser still running from before): when the new VS Code window hadn't reached that browser yet (it can answer slowly after the computer slept), opening made a second page and then closed the old one as a double — the song stopped and its queue was lost (the log said "two music player windows, closed one" twice). Opening now waits for that and uses the page that is there: what played plays on.
- **Fixed: a busy page was loaded again** (just opened, or a slow machine): when the page didn't answer within 3 seconds, going to another page in it (a shortcut, a list, an album) loaded it all over again (the site asked "Leave site?", the lists started over). It's now waited for (up to 10 seconds), and the page goes on inside the site.
- **Fixed: "The list changed. Try again." over and over** (`Compact`, the `⋮` menu, likes and opening an item): an item was only found if the whole page still had the same lists, and YouTube Music's home keeps loading shelves for a while. An item is now found by its title (where it was, or the only one of that title elsewhere). When it really is gone, the list is read again at once, so trying again works.
- **Fixed: some tiles' `⋮` didn't open** (Music, e.g. the last albums of a row that scrolls sideways): YouTube Music draws such a tile bare (no `⋮`, no play button) until a real pointer comes over it, and events made in the page didn't do it. The tile is now brought into view and the pointer moved over its picture (as yours would, in the hidden player window), then its menu opens as any other.
- **Diagnostics**: the time to the `Page` view's first picture counts from when the view came up (it counted from opening the player, time spent in `Compact` included: "26.9 s" for a picture that took 1 s). The memory saving every 10 minutes while nothing is shown is logged once per stretch (hours of the same line pushed the rest out of the log).

## 1.0.2

- **The "listen on this device?" question as a VS Code notification**: an account plays on one device at a time, so when you play on your phone, YouTube Music pauses VS Code and asks whether to listen here instead. The `Compact` view could not show that dialog, and no button worked until it was answered. Now a VS Code notification shows the site's question and buttons. Your pick is done as is; closing the notification or not answering within 10 seconds keeps playing in VS Code (the other device stops). Pressing play doesn't ask: it plays in VS Code.

## 1.0.1

- **`Play all` starts the list from the beginning** (Music and YouTube): in lists like `Liked music` or `Liked videos`, `Play all` now starts from the first song even when that list is already playing or paused. Before, the song playing went on (Music), or, when a video you had just liked topped the list, only that video played on without the list (YouTube).

## 1.0.0 — First release

- The first release of YouTube Music Player for VS Code, with the same features as 0.14.1.
- The extension ID is now `21HoKim.youtube-music-player-vscode` (the old one is taken on the Marketplace by another extension). If you used a 0.x version, uninstall the old extension and install this one. The signed-in player profile moves over the first time it starts.

## 0.14.1 — Public repository

- **Pictures show**: so that the README's pictures show on VS Code's extension page and the Marketplace, a public repository with just the introduction, pictures and issues (no code) is linked: https://github.com/21HoKim/youtube-music-player-vscode
- **Reporting problems**: open a [GitHub issue](https://github.com/21HoKim/youtube-music-player-vscode/issues) with the output of `Copy diagnostics` (also in the README).
- The list of changes is written for people who use the extension (development notes left out).

## 0.14.0 — Named YouTube Music Player, a new icon

- **Name**: on the Marketplace, `YouTube Music Player for VS Code` (display names must be unique there, and `YouTube Music Player` is taken). Inside VS Code, `YouTube Music Player`: Activity Bar, sidebar title, settings, Command Palette (`YouTube Music Player: …`), diagnostics. The description starts by saying the extension is unofficial (English, 한국어, 日本語). The extension ID and setting keys stay the same, so there is nothing to reinstall or sign in again.
- **Icon**: a white play button on a red circle (a picture the author provided), cleaned up and centered. The Activity Bar icon is the play button in a circle. Marketplace banner in dark gray.

## 0.13.0 — Less memory and disk

- **Unused YouTube list pages close**: the hidden page that reads YouTube's lists for the `Compact` view closes when the lists go unseen for over 90 seconds (the player up, or the sidebar closed), and opens again on the list you were on. The video plays on meanwhile. That page draws at 1x whatever the screen scaling, so it draws less and the site sends smaller pictures. After browsing many lists it gets heavy, so it opens fresh on the next one.
- **Caches let go when nothing shows**: when neither the picture nor the lists have been seen for a minute, the player browser gets a low-memory signal so its pages drop cached pictures, fonts and script leftovers (at most every 10 minutes). Playback and position are untouched.
- **Lighter sidebar lists**: pictures in the lists and the queue come at the size they are drawn (YouTube videos 120×90 instead of 320×180). Rows out of view aren't drawn until they come close. Remembered pages: 8 instead of 16, and only the first 60 items of pages you left. When a list page opens again and the site's list is shorter, rows you never scrolled to are dropped, and rows you already scrolled past stay until the site catches up.
- **Disk cache that kept growing (900 MB and more)**: the player browser's page and picture cache is capped at 100 MB. When its cache folders (pages, compiled scripts, sites' service workers, GPU shaders, crash reports…) together pass 250 MB, they are cleared while the browser is closed: after VS Code closes and the browser exits, and before the browser starts (at most twice a day). Sign-in and site settings stay. Turned off: keeping pages you left in memory for "back", downloading machine-learning models and hints, looking for cast devices.
- **The browser stayed open after VS Code closed (0.12.0)**: the 0.12.0 package lacked the watchdog process file, so the hidden player browser stayed open, paused, after VS Code closed (the `closeWithVSCode` setting did nothing). It is in the package again.
- `Copy diagnostics` includes each page's script memory and element count, the list page's state, the last cache release, and the profile's disk use (largest cache folders first).

## 0.12.0 — New icon, a single-file package, new license

- **New icon**: a white note on a red circle. The Activity Bar icon is the same note.
- **Bundled, minified package**: the extension's code (with the ws library it uses) is one file, `dist/extension.js`, and the sidebar's and editor tab's scripts and styles are minified. No sources and no `node_modules` in the package. It reads one file at startup instead of dozens. It works the same.
- **License**: changed from MIT to a proprietary license. Free to install and use; copying, modifying or distributing the code needs permission. The notices for the open-source code included (ws, MIT) are in `THIRD_PARTY_NOTICES.txt`.
- README: the development docs link is gone, and a `Something wrong?` section explains `Copy diagnostics` (Korean and English).

## 0.11.0 — Accurate position, a real "previous", new introduction and icon

- **Wrong position and length fixed**: a 20-second song showed as 40 seconds, a song just started looked long under way, and songs seemed to skip ahead. YouTube (YouTube Music especially) plays songs one after another in one media stream, so the video element's clock runs on across songs. Position and length now come from the player's own count (from the current song's start). 10-second skips move inside the current song exactly (before, they could jump into the next one).
- **YouTube's `Previous` goes to the previous video**: it used to only go back to the start. Now it goes to the previous video of the playlist, else back through the videos watched in this player one by one, and to the start only when there are none. The status bar's and the command's `Previous` do the same.
- **Songs that showed as lists**: in YouTube Music rows like "Listen again", videos and songs (cover videos and the like) showed as `›` lists, and opening one led to a "nothing to show" page. Songs are now recognized by their link and picture shape even when the page gives no data, and play right away. Mixes (radio) play right away too. If something opened as a list plays a song after all, the view goes straight back to the list you were on.
- **`Show player window` button and command removed**: from the sidebar's title bar and the status bar's hints (it only switched to the YouTube page, which another button does).
- **New introduction**: a shorter, feature-first README with screenshots (Korean + English). Shorter Marketplace descriptions (Korean, English, Japanese).
- **New icon**: `‹ ▶ ›` on a purple-to-pink gradient. (The YouTube Music logo is a Google trademark, so it can't be used or imitated.)
- With the lists showing, the Music shortcuts light up for the player's page even before the list is read.

## 0.10.1 — Lists that don't interrupt the video, an arrow handle, the current page highlighted

- **YouTube: the video stopped or started over while you browsed lists**: pressing a shortcut or folding the player while a video played sent the player's page away from the video page, so the video stopped (moving into the site's mini player) or started over when the player came back up. YouTube's lists now come from a separate list-only page, so shortcuts, search, loading more and opening playlists never touch the video that plays. Only clicking a video in a list moves the player to it. Nothing plays on the list page (channel trailers and the like), and it closes with the YouTube player.
- Folding the player no longer sends the site to another page just because the list is short (the cause of leaving the video page in 0.10.0).
- When the site's mini player can't be expanded again, the same video opens at the current time (`t=`) and with its playlist (so it doesn't start over).
- **Just an arrow on the handle**: the handle at the top shows `⌄`, without the name of the page it returns to.
- **The current page's shortcut lights up**: the shortcut of the page the list shows (Library, Subscriptions…) is highlighted like the pressed side of `Compact`/`Page`. It changes the moment you click, and scrolls into view if it is out of the row. In `Page`, it follows the player's page.
- With the list showing, a search or a YouTube page address typed in the input opens in the list too (playback untouched).

## 0.10.0 — A player that slides up and down, endless lists

- **The player as a sheet over the list**: like the YouTube Music app, the `Compact` player sits on top of the list. Click the handle at the top (`⌄ page name`) or drag it down: it slides away and the list of the last page you went to is right there. Click the now-playing bar at the bottom or drag it up: the player comes back. No more pressing Home again to get back. Clicking a video (YouTube) brings the sheet up; clicking a song (Music) plays it in the bar while you keep browsing. The list behind stays the same while the player is on a video page. `←` goes to the list page you saw before.
- **Endless lists**: lists like search results, home and playlists stopped after a dozen items. Scrolling near the end, or turning the wheel at the end, now has the site load the next items (it shows the site's "more" marker at the end of its list), and they are added at the end (`Loading more…`). It stops when the site has no more. Up to 600 items per page.
- **More at the end of the queue too**: scrolling to the end of the queue, or turning the wheel there, loads the next songs from the site and adds them right below (no waiting for playback to get there).
- **Tidier YouTube lists**: titled groups among search results (like "People also watched") show on their own, and the results run on after them as one list. A Shorts group's title no longer ends up as the title of other results.
- **Lighter**: when a list hasn't changed, the page just says "same" (instead of sending hundreds of items every time). Lists aren't read while the player is up. Clicking an item of a list the page has since changed opens that item's own address instead of whatever is in its place now.

## 0.9.0 — YouTube in the sidebar too, the whole queue, faster lists

- **YouTube in the sidebar too**: like YouTube Music, the YouTube tab plays right there (so free accounts without YouTube Music can use it as a music player too). In `Compact`, the card shows the video itself (click to play/pause); `Page` is the YouTube page. Shortcuts (Home, Subscriptions, History, Watch later, Liked videos) and search results come as lists (no ads, no Shorts); playlists open with `Play all`. `Show in editor` plays it big in an editor tab; closing the tab brings it back to the sidebar (it doesn't stop).
- **The whole queue**: no more 30-song limit. Unfolded, the song playing is at the top; scroll up for earlier songs and down for later ones, 40 at a time. At the end of the list, the site is asked for more. The state carries just the count and the song playing, so it's lighter.
- **Faster list switching**: a shortcut shows the page name and a loading bar at once, and pages you've seen show their remembered list first. A new page's list is checked every 0.2 seconds until ready (it was 1.5 seconds).
- **Missing thumbnails**: YouTube Music's "Liked music" cover (`www.gstatic.com`) was blocked; it isn't now. Pictures whose address lacks `https:` load too.
- **The now-playing bar in list view**: the bar that floated under the list sits at the very bottom of the panel (no gap). A slightly different background, a border and shadow on top, a progress line, and play and next buttons.

## 0.8.0 — The extension's display language, a mute button, a queue that unfolds downward

- **The globe sets this extension's language**: in 0.7.0 the globe changed the YouTube site's language, but it was meant for the extension itself. The sidebar, editor tab, status bar, menus and notifications now show in the language you pick: 한국어, English or 日本語 (VS Code's language at first). Command names in the Command Palette and setting descriptions follow VS Code's language.
- **The YouTube site's language is automatic again**: the site language set in 0.7.0 (`hl` in the `PREF` cookie) is cleared once at the first start, back to the browser's and the OS's language.
- **Volume in the status bar is a single mute button**: `↓ 30 ↑` was too wide because of the spacing between items (set by VS Code). Click the speaker to mute/unmute; hover for the current volume. The `Volume Up/Down` commands stay, for key bindings.
- **The queue bar right under the buttons**: it stays under `Show page` and `Close`, and unfolds downward to fill the space left. It doesn't cover the player above, and the list scrolls on its own.
- Shortcut row: its right end fades out to show there is more, and the mouse wheel scrolls it sideways.

## 0.7.0 — No more flicker, simple lists, a foldable queue, account and language

- **The picture flickered every 2–3 seconds**: 0.6.0 laid the page out again at every status check, so the picture flickered, positions jumped and the cursor came and went. Layout now happens only when the sidebar's size or scaling changes. The page's viewport size is no longer changed (`dontSetVisibleSize`), so there is no need to shake the window after resizing.
- **Shortcuts only show**: shortcuts like `Liked music` started playing their list by themselves. Lists only play right away when you paste a link.
- **Going to the library doesn't cut the song**: moving within YouTube Music now clicks the site's own menu item (else sends the site's navigation event) and checks more broadly that the move started. Only addresses that still don't work load anew, as before.
- **`Compact` by default**: the `Compact` player shows first, and the buttons read `Compact` · `Page`.
- **Simple lists**: in `Compact`, Home, Explore, Library, Liked music, History or a search show that page as a list. Playlists and albums open, songs play on click, `Play all`, `←` back. The bar at the bottom shows the song playing; click it to get back to the player.
- **A foldable queue**: the queue folds into a bar at the bottom (`Queue · count`) and unfolds upward on click. It remembers whether it's open.
- **An accurate queue**: YouTube Music keeps a hidden counterpart for each song (its audio or music video version); reading those too added items without thumbnails and showed two "playing" items. Fixed.
- **A simpler status bar**: `‹` · `⏯ title` (shorter) · `›` · `↓ 30 ↑`. The arrows change the volume by 5%, the number mutes. No more `%`.
- **Account and language**: a person icon (sign in, sign in with another account, sign out) and a globe (YouTube's display language, 13 languages) at the top right of the sidebar. The `vscodeYoutube.language` setting changes it too.

## 0.6.0 — Unfrozen, moving inside the site, a queue, remembered volume

- **No button worked**: pressing a Music shortcut like `History` made YouTube Music ask "Leave site?", which nobody could answer in an off-screen window, so the page froze ("DevTools response timeout: Page.navigate") and the next song didn't play either. Such dialogs are now answered at once, and a slow player no longer holds up the other player's buttons and state.
- **Moving inside the site**: searches, shortcuts and queue items move within the YouTube / YouTube Music app instead of loading the page anew. Faster, and the song doesn't stop (addresses that don't work that way load as before).
- **Queue**: under the `Compact` view and the YouTube remote, the queue shows (YouTube Music's queue, a YouTube playlist, else Up next). Click to play it. Searching or using a shortcut in `Compact` switches to `Page`.
- **Thumbnails and titles change at once**: the thumbnail, which used to change 4–5 seconds after the video did, comes straight from the player.
- **Volume**: 30% at first. Music and YouTube each remember the volume you set, for the next song, the next video and the next start. The status bar's volume tooltip is a picture slider that fills smoothly to where you click (VS Code tooltips are Markdown only, so no dragging or vertical slider).
- **Shorts tab removed**: just Music and YouTube. Shorts links open in YouTube. The Shorts-only rules (muted start, playing on after Shorts) are gone too.
- Fixed: the picture could freeze after a few frames when resizing or when a second VS Code window took it over.

## 0.5.0 — Polish: no empty space, a quiet start, exact volume

- **No empty space in the sidebar view**: narrowing the sidebar or zooming VS Code out left empty space above and below. The page is now laid out in the view's shape (scaled up in the same shape when narrower than 320px) and drawn at a scale that fits the off-screen window. The picture is the view's actual pixel size, so it's sharper, and clicks land exactly. When the window can't be bigger than the screen, the visible area is measured and fitted again.
- **Fewer stutters**: when VS Code falls a few frames behind, the browser pauses encoding briefly and then goes on. Before, it dropped the backlog and waited for a key frame, which stuttered. Higher bitrate too (at least 1.2 Mbps).
- **A quiet start**: starting VS Code (or reloading the window) doesn't resume what played before. A player that reopens after signing in opens paused. Press play and it starts right away. The browser no longer restores its last tabs.
- **Status bar**: its four items always stay together (no other extension's icon in between). The title has a fixed width and ends in `…` when long (the status bar moves only by whole characters, so a scrolling title stuttered); the full title is in the tooltip. The volume tooltip is a YouTube-like track (5% steps) that changes the moment you click. Volume up/down go 5% at a time.
- **Exact volume**: changing the volume in YouTube Music made the site set it back to an old value (40% became 20%). Fixed.
- **A `Compact` view in the sidebar**: in the Music and Shorts tabs, a small player (artwork, a smoothly scrolling title, position, a real volume slider) instead of `Page`. Lighter, since no picture is sent.
- Cleanup: unused code removed (the scrolling title, resuming after reload).

## 0.4.0 — Fast and light: the browser plays the sound, the picture comes as video

- **The browser plays the sound itself**: the off-screen browser plays the sound directly. Same quality and latency as a browser tab, and it doesn't stop when you fold the sidebar or look at another tab. The sound handling on VS Code's side (PCM, `🔈 Turn on sound`) is gone.
- **The picture as video**: instead of JPEG pictures, WebCodecs video (AV1 or VP9 with a hardware encoder, else VP8) is sent and decoded and drawn in VS Code. A fraction of the data (about 0.3–1 Mbps at sidebar size). JPEG pictures only when VS Code has no video decoder.
  - The next frame is sent only after VS Code draws one. When it falls behind, the backlog is dropped and it goes on from the next key frame, so the picture never lags further and further, and VS Code doesn't slow down.
  - Only what shows is sent: not for a tab not shown in the sidebar, a folded sidebar, an editor tab in the background, or a minimized window (capture stops after 30 seconds unseen). The picture is back within 0.2 seconds when it shows again.
  - The page area is cropped in the encoder. The browser's Region Capture sometimes stopped the capture, so it isn't used.
- **Playback rules**
  - Only one of Music and YouTube plays sound: playing one pauses the other (now at once, without waiting for the next status check).
  - Shorts play muted each time they show. Unmuting with the Shorts button pauses Music and YouTube; muting Shorts again or going to another tab resumes them.
  - Shorts play only while you see them. Music and YouTube go on playing out of view.
- **Status bar player**: `⏮` · `⏯ title` (scrolls slowly when long) · `⏭` · `🔊 volume`. Volume: click to mute; hover for a step bar and `-`/`+`; `Set Volume` changes it at once with ↑↓ and Esc puts it back. Commands: mute/unmute, volume up / down / set.
- **Stops the moment VS Code closes**: closing the last VS Code window pauses all players at once (before, the sound went on for about 15 seconds). After a window reload, playback goes on. With `closeWithVSCode` off, the browser stays open and just pauses.
- Fixed: after the browser restarted (without GPU, after signing in), two of the same player page could appear with their sound overlapping.

## 0.3.2 — Sending what VS Code can play

- **Black screen, no sound**: the webview of VS Code 1.146 (Electron 43) on Windows could play no WebM (VP8/VP9/Opus) through Media Source (`isTypeSupported` was false), so the picture was black and there was no sound.
  - The view now first says which formats it can play, and the stream follows:
    - WebM (VP8/VP9 + Opus) if it plays it: WebM as before
    - Video only: WebM video + PCM sound (Web Audio)
    - Neither: JPEG pictures (DevTools screencast, drawn on a canvas) + PCM sound. No video decoder needed at all.
  - If the view can't play what it gets, it moves to the next format at once. Automatic recovery has a "JPEG pictures" step too.
  - When the view is hidden, JPEG pictures stop and the sound goes on.
  - If VS Code blocks sound until a click, a `🔈 Turn on sound` button shows. One click on the picture works too.
- An error message was covered by a "playing" state right after it, leaving just a black screen. Fixed.
- A page with nothing moving shows its first picture as soon as capture starts.
- `Show in a separate window` works with workspace settings too.
- Diagnostics include the formats the view can play, the transfer mode and the sound state.

## 0.3.1 — Hidden off-screen window, default browser, black-screen recovery

- **No visible window**: on Windows, the off-screen player window's taskbar button and Alt+Tab entry are hidden. A new player window doesn't take VS Code's keyboard focus. A window that gets minimized or moved on screen goes back off-screen (and the off-screen position avoids Windows' minimized coordinates, -32000).
- **Default browser first**: if your default browser is Chrome, Edge, Whale, Brave, Vivaldi or Chromium, it is the player. Otherwise Chrome, then Edge, as before. Whale and Vivaldi are found too. Your everyday profile isn't used: the extension has a profile of its own.
- **Black-screen recovery**: every few seconds the player's side (frames captured, brightness) and VS Code's side (frames decoded, brightness, buffer) are checked. When no picture shows, fixes are tried in turn, by cause:
  - Capture black or empty: new recording → no area cropping → restart the browser without GPU (remembered)
  - VS Code can't show it: new recording → VP9 → no area cropping
  - Still nothing: `Retry` · `Show in a separate window` · `Copy diagnostics` over the picture
- When data piles up but playback stalls, recording starts anew. Recordings have a key frame every 2 seconds, and only old buffer is cleared.
- **Copy diagnostics**: from the Command Palette, the sidebar menu or the button over the picture, the browser, window and picture-transfer state and recent logs go to the clipboard (user names and emails masked).
- The sign-in window and the player browser don't hold the same profile at once: it waits until the earlier browser has fully exited (killing it if it doesn't).
- The connecting spinner actually shows, and `Retry` appears if it takes long. A dropped connection shows `Reconnect` instead of a black screen.

## 0.3.0 — Playing inside VS Code, sign-in fixed

- **Playing inside VS Code**: Chrome/Edge runs off-screen, and its tab's picture and sound are sent to VS Code live, as VP8/Opus WebM that VS Code can play, through Media Source.
  - YouTube Music and Shorts show in the sidebar, YouTube in an editor tab, as the real YouTube page. Clicks, wheel, keyboard and Korean input go to that tab.
  - The picture follows the size of the sidebar or tab.
  - The YouTube tab has back/forward/home, search and links, fit to window, PIP, and moving to a new window. YouTube's fullscreen maximizes the editor area.
  - Links that open new windows open in the same player for YouTube, and in your default browser for other sites.
  - Opening the same player in two VS Code windows moves the picture to the later one (`Show here` brings it back).
  - The separate-window mode stays as `vscodeYoutube.player.display: "window"`. A `Show in a separate window` button appears for browsers that can't send the picture.
- **Google sign-in fixed**: it was blocked with "Couldn't sign you in — This browser or app may not be secure".
  - Cause: Chrome sets `navigator.webdriver` to `true` as soon as a remote debugging port is open.
  - Signing in now opens the same profile in a plain window without debugging. YouTube's sign-in button switches to it automatically. Closing the window or pressing `Finish sign-in` reopens the player.

## 0.2.0 — A Chrome/Edge app window and a VS Code remote

The Chromium in VS Code's webview lacks the codecs YouTube uses, so playing inside VS Code failed with "An error occurred in the HTML5 player" (error 5). Playback was redone from the ground up.

- The real YouTube Music, Shorts and YouTube play in a small app window of the installed Chrome/Edge (or Brave, Chromium), and the sidebar and status bar are the remote.
- No API keys, Google Cloud project or OAuth setup anymore. Sign in once, in the player window.
- YouTube Music links open as they are, unlisted and private playlists included.
- A window per mode (tall for Music and Shorts, 16:9 for YouTube), remembered window positions, one plays at a time.
- YouTube video fit to window, PIP (always-on-top small window), 10 seconds back/forward.
- Closing VS Code closes the players. A window reload or another open VS Code window keeps playing, and it reconnects.
- If no browser is found, the sidebar explains how to download one or set its path.
- Removed: YouTube Data API search and feeds, Google OAuth sign-in, the local embed bridge, the editor player panel.

## 0.1.1

- Opening a playlist without sign-in or an API key: unlisted and private playlists, which the embedded player refuses with error 150, are detected at once, without waiting 15 seconds, with the reason and buttons to set an API key or sign in.
- Playlists are looked up with a separate "probe" player (muted, not playing), so the song playing isn't disturbed.
- Pasting a song link inside a playlist (`watch?v=…&list=…`) opens the playlist and plays from that song.
- A playlist URL entered in the Shorts tab opens in the Music tab.
- The bridge checks messages from the parent webview by frame (source) instead of origin.

## 0.1.0 — First version

- A sidebar with an Activity Bar icon and Music / Shorts / YouTube tabs
- Music: your playlists and likes with Google sign-in (OAuth + PKCE), shuffle, repeat, queue, search; public playlist URLs without signing in; status bar and mini player
- Shorts: a 9:16 vertical player, keyboard and wheel to move on, keyword feeds (API key or sign-in), URL playback
- YouTube: search, trending, recently watched, playing across the editor area, moving to a new window and playing on
- A 127.0.0.1 player bridge to get around YouTube embed error 153
