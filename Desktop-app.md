# Desktop app

## Sidebar

| Section | What it does |
|---|---|
| ALBUM | All albums as a grid. Albums are grouped by name. |
| BRANI (songs) | Every song, with shuffle. |
| ARTISTI (artists) | Artists and their albums. |
| PREFERITI (favorites) | Songs with the heart, newest first. |
| PLAYLIST | Your playlists, with cover and description. |
| ASCOLTI (listening) | Stats for this month, this year or all time: plays, minutes, top songs, artists, albums and genres. |
| TELEFONO (phone) | Sync, import, lyrics and app install. See [Syncing with the phone](Syncing-with-the-phone). |
| IMPOSTAZIONI (settings) | Library folders, duplicates, downloads, full screen, appearance, audio output, equalizer, phone. |

Click the **XAOS** logo to open this project on GitHub. When its dot pulses, a newer release is out and the click opens it.

## Track menu

Right click a song, or use the three dots, for: favorite, add to playlist, **VAI ALL'ALBUM** (go to album), **VAI ALL'ARTISTA** (go to artist), **MODIFICA INFO** (edit info), **TESTO** (lyrics) and show in folder. The same menu opens with a right click on the playing song in the player bar.

## Player

- **Player bar**: heart, transport, seek bar, volume (the mouse wheel over it changes the volume), lyrics, mini player, full screen.
- **Full screen**: large cover, up next, lyrics. Three backgrounds: dot grid, waveform (the whole song as dots; click to seek) and blurred artwork. "IN RIPRODUZIONE DA" (playing from) at the top takes you back to the album or playlist. Keys: Esc closes, Space plays or pauses, arrows skip 10 seconds.
- **Mini player**: a small card that stays on top of other windows. Drag it anywhere; the button on the cover brings Xaos back.
- **Windows controls**: previous, play and next under the taskbar thumbnail, the Windows media flyout, and the keyboard media keys.

## Lyrics

The microphone button opens the lyrics panel. Synced lyrics (LRC timestamps) follow the song and light up the current line; click a line to jump there. **TESTO** in the track menu opens the editor, where you can type lyrics or search LRCLIB. Lyrics are saved inside the file, and in its MP3 copy if there is one, so the phone can read them.

## Editing

- **MODIFICA INFO** on a song writes title, artist, album, genre, year, track number and cover into the file.
- **MODIFICA** on an album changes album name, album artist, genre, year and cover for all its songs, and the **track order**: drag the handle or use the arrows. Saving turns each position into the track number.

## Duplicates

The same song in the same album can exist in several files. Xaos shows it once:

- different formats (FLAC, MP3, M4A) are versions, not duplicates: the best one plays, and an MP3 copy is what goes to the phone;
- identical copies in the same format are listed in **IMPOSTAZIONI > DOPPIONI**, where you can move them to the Recycle Bin.

## Your data

Settings, the library index, favorites, playlists, history and caches live in `%USERPROFILE%\.xaos`. Uninstalling Xaos does not remove them.

Only one copy of Xaos runs at a time: opening it again brings the running one to the front.
