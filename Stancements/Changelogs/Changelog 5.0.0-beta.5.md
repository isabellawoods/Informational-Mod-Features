![Stancements 5.0.0 Beta 5 changelog photo](Assets/5.0.0-beta.5.png)

<h1 style="text-align: center;">- Stancements 5.0.0 Beta 5 -</h1>

> **Written On:** 20-12-26 - **Last Updated:** 20-12-26 - **Download**: [`1.21.1`](https://github.com/isabellawoods/Stancements/releases/download/5.0.0-beta.5%2B1.21.1/stancements-neoforge-5.0.0-beta.5+1.21.1.jar) | [`26.1.2`](https://github.com/isabellawoods/Stancements/releases/download/5.0.0-beta.5%2B26.1.2/stancements-neoforge-5.0.0-beta.5+26.1.2.jar)

**5.0.0 Beta 5** (stylized as **5.0.0-beta.5** in the `.jar` file) is a minor update of *Stancements* released on December 11, 2026 on 1.21.1[^1], and on December 20, 2026 on 26.1.2[^2]. It makes several improvements to inventory/pocket recorders, and updates the description of music discs to include album information, if available.

## Additions
### Blocks
- Added the *NeoForge* item handler capabilities to music recorders and album blocks. This means these blocks should better interact with modded blocks.

### Items
- Updated the default music disc tooltip with an extended version that shows the album as well.
  - ![](Assets/5.0.0-beta.5/extended_jukebox_song_tooltip.png)
  - The album cover art is shown on the left side, with the song name, authors and album being shown besides it. The song's position in the album is also shown.
  - The cover art frame and song name use the color from the item's name or rarity.
  - If a music disc is not included in an album, it falls back to the vanilla single-line display.
  - This extended tooltip is shown when the **Updated**<sup>[1.21.1]</sup> / **Extended**<sup>[26.1.2]</sup> **Jukebox Song Tooltip** option is enabled.
  - When first rendered, it builds a map of all tracks to their albums (`ALBUM_LISTINGS`), and their position within them (`LISTING_POSITIONS`). These are located in *Album*.
  - **\[1.21]** Its hiding identifier is `stancements:extended_jukebox_song`.
- Updated the tooltip of cassette tapes.
  - ![](Assets/5.0.0-beta.5/paginated_cassette_tapes.png)
  - Cassette tapes and inventory recorders now show their stored tracks in pages, instead of one giant list shown when holding Shift. Pages can be turned using the mouse scroll wheel.
  - The page the tape is in is not stored in the item, so it always resets to the last page.
  - By default, there are 5 tracks per page. This is controlled by the **Tracks per Recorder Page** (`item.tracksPerRecorderPage`) option.

### Miscellaneous
- **\[1.21]** Music recording now works when [*Music Delay Remover (Infinite Music)*](https://modrinth.com/mod/infinite-music) is installed.
  - However, ambient music discs blocking vanilla music doesn't work with the mod.
- Added 256×256 cover art for all registered vanilla albums (and some modded ones).
  - These are simply compressed version of the original art. In the future I plan to have proper, pixelated 128×128 version of the cover art.
- **\[26.1]** Added albums for songs in the "Chase the Skies" and "Lava Chicken" albums.
- Added a subtitle for the *Enderscape* "decay" music disc modifier: *"Music Recorder echoes"* / *"Gravador de Música chia"*.

### [Recorder Modded Songs](/Melony%20Studios%20Wiki/Resource%20Packs/Recorder%20Modded%20Songs.md) pack
- Added the following albums for these **1.21** mods:
  - ***Create: Aeronautics***: "Create Aeronautics";
  - ***The Aether***: "The Aether Original Soundtrack", "Aether", "one cube cubed is still one cube";
  - ***Vanilla Backport***: "Minecraft: Chase the Skies (Original Game Soundtrack)", "Minecraft: Lava Chicken (Original Game Soundtrack)", "Minecraft: Chaos Cubed (Original Game Soundtrack)";
  - **Others**: "Minecraft: Flurry (Original Game Soundtrack)".
- Added the following albums for these **26.1** mods:
  - ***Enderscape***: "Enderscape";
  - ***Biomes O'Plenty***: "BOP Volume 1", "Traversia";
  - ***Nature's Spirit***: "Natures Spirit";
  - ***Rediscovered***: "Magnetic Circuit";
  - ***The Aether II***: "The Aether II Original Soundtrack", "Ascending Dawn", "The Aether II - Alpha 1 Original Soundtrack", "Aether", "The Scrapbook";
  - **Others**: "Minecraft: Chaos Cubed (Original Game Soundtrack)", "Minecraft: Flurry (Original Game Soundtrack)".

## Changes
### Blocks
- Support shelves and glass casings can now be waterlogged by right-clicking them with a water bucket.
- **\[26.1]** Music recorders can now copy engraved discs from *The Aether II*, as its `music_block` is now considered a block-based music source.
- **\[1.21]** Music remixers no longer occlude the block placed behind them.
- When powered, the music remixer casing is now waterlogged if the block above it is water.

### Items
- Turning on an inventory recorder now makes try to it record the currently playing track.
  - If it can, the recording message from music recorders is shown in gray: *"Recording "\<song>", by \<author(s)>..."*.
  - This is shown 2 seconds after turning it on, controlled by the **Action Bar Display Delay Ticks** (`item.actionBarDisplayDelayTicks`) option.
- Turning off an inventory recorder while it's recording now shows *"Recording canceled"* in red on the action bar.
  - This is shown 2 seconds after turning it off, controlled by the same option listed above.
- Fixed the insert/remove tape sounds of inventory recorders being swapped.
- Turning off an inventory recorder while it's recording now properly clears the track being recorded.
- Recorded discs now use *Reutilities* `1.6.0`'s **color pickers** for the label color.
  - This means the label colors are now the same when using the same world seed, and have a wider range of colors they can be.
- Updated the texture of the *Stancements* logo to have a black drop shadow.
- **\[1.21]** Banners can now be equipped on the head slot via dispensers.
- When the **Add Items to Vanilla Tabs** option is enabled, (tinted) glass casings are now located after music remixers instead of crafting table cloths.
- Fully hiding the cassette tape / pocket recorder tooltips no longer crash the game.
- The track storage tooltip can now hidden using the:
  - **\[1.21]** `stancements:track_storage` identifier in the `reutilies:hide_components` component, or the vanilla `hide_tooltip` component;
  - **\[26.1]** Vanilla `tooltip_display` component.

### Translations
- Updated the README to include information about this mod's contents, and provide links to the issue tracker, documentation and releases pages.
- Changed the `/mstudios develop/send_track_to_server` error messages to specify that it couldn't find a *valid* inventory recorder.
- **\[26.1]** Updated the support shelf tag translations to match the new tag name.
- **\[26.1]** The mod's display link now points to its Modrinth page, again.
  - Except this time it's *actually under review (as of writing this)*.
- **\[Bra. Portuguese]** All translations that used "música de toca-disco" have been change to use "faixa-jukebox".
- **\[Bra. Portuguese]** Changed most instances of "toca-discos" to "jukebox", to comply with the vanilla translation.
- **\[Bra. Portuguese]** Fixed a typo in the **Music Discs Block Ambient Music** options: "bloqueam" to "bloqueiam".
- **\[Bra. Portuguese]** The **Screen Music Blacklist** option's description is now fully translated.
- **\[Bra. Portuguese]** Added a missing verb in some subtitle translations:
  - *"Botão do Gravador de Bolso **é** clicado"*;
  - *"Fita Cassete **é** removida"*.

### Miscellaneous
- *Stancements* now requires *Reutilities* `1.6.0` and up to run.
- The `Vanillin Records` advancement is now updated correctly when recording a song.
- **\[26.1]** *Stancements* now has a proper icon and banner in the new *NeoForge* mod list screen.
- **\[1.21]** Fixed a potential crash when showing an untranslated track in a music recorder on *Jade*.
- *Track* display names now have a near-white text color when unresolved, and magenta when resolved.
  - These are shown in cassette tapes, inventory recorders, and on the music recorder in *Jade*.

## Removals
### Miscellaneous
- **\[1.21]** Moved the `/mstudios help` command, and all associated features, to *Reutilities*.

## Technical
### Additions
- **\[1.21]** Added the `recorded_disc` color picker.
  - Its target colors are more saturated versions of the 16 base colors, plus the accent colors of *Reutilities* and *Stancements*.
- **\[1.21]** Added the `style_recordable_disc/color_picker` loot function, with the following fields (both required):
  - ![*(compound)*](/Revaried/Docs/Tags/compound_tag.png) **fallback_color_setter** is the `color_pick_dyed_color` loot function from *Reutilities*.
  - ![*(compound)*](/Revaried/Docs/Tags/compound_tag.png) **fallback_label_setter** works the same as the `/dye_color` variant of this function.
- Added the `delayed_action_bar_display` data component type, with the following fields (both required):
  - ![*(compound or string)*](/Revaried/Docs/Tags/compound_tag.png)![](/Revaried/Docs/Tags/string_tag.png) **text** is the text *Component* that will be shown;
  - ![*(long)*](/Revaried/Docs/Tags/long_tag.png) **display_tick** is the game tick when the stored text will be shown.
  - This component is used by inventory recorders to show the *"Recording "\<song>", by \<author(s)>..."* / *"Recording canceled"* messages.

### Changes
- **\[1.21]** Recorded discs now use the newly added `recorded_disc` color picker to color the disc label.
- Renamed the existing `style_recordable_disc` loot function to `style_recordable_disc/dye_color`.
- **\[1.21]** *RecordedDiscStyle*'s color field now uses *Optional* like in 26.1, and now only accepts hexadecimal values with 6 digits.
  - Due to being an *Optional*, it can no longer be set to `-1`.
- **\[1.21]** Bumped the Mixin compatibility level to `JAVA_21`, from `JAVA_17`.
- Updated the dependencies for this mod:

| Dependency    | On 1.21.1                                                                           | On 26.1.2              |
| ------------- | ----------------------------------------------------------------------------------- | ---------------------- |
| *NeoForge*    | -                                                                                   | `26.1.2.130`           |
| *Reutilities* | [`1.6.2`](https://github.com/isabellawoods/Reutilities/releases/tag/1.6.2%2B1.21.1) | `2.6.2` (not released) |
- Moved the *MusicVolumes* record from inside *StartRecordingAttempt* to `misc.recording`.
- **\[1.21]** Moved *STLootTables* to `misc.loot`.
- **\[26.1]** Moved `EQUIPMENT_SLOT_INDEXES` from *SendClientTrack* to *MusicStation*.
- Renamed the `data.misc` package to `data.registry`, to match my other mods.
- Updated most instances of the `minecraft` namespace to use `DEFAULT_NAMESPACE` in *ResourceLocation*<sup>[1.21.1]</sup> / *Identifier*<sup>[26.1.2]</sup>.
- Renamed the following methods, fields and classes:

| Class                            | Old name                 | New name                |
| -------------------------------- | ------------------------ | ----------------------- |
| BlockBasedMusicSource            | `song()`                 | `track()`               |
| BlockBasedMusicSource            | `sourceSongFromItem()`   | `sourceTrackFromItem()` |
| RequestRecordingAttempt          | `recordableDisc()`       | `recordableItem()`      |
| **\[1.21]** ServerPayloadHandler | `receiveClientMusicID()` | `receiveClientTrack()`  |
| StartRecordingAttemptEvent       | `recordMusic()`          | `recordTrack()`         |
| **\[26.1]** STModelProvider      | `createShelf()`          | `createSupportShelf()`  |
| **\[26.1]** STBlockTypes         | `SHELF`                  | `SUPPORT_SHELF`         |
| **\[26.1]** STModelTemplates     | `SHELF`                  | `SUPPORT_SHELF`         |
| TrackStorage                     | `TEXT_COLOR`             | `UNRESOLVED_TEXT_COLOR` |
| BlockBasedMusicPlayer            | *N/A*                    | BlockBasedMusicSource   |
| PocketRecorderItem               | *N/A*                    | InventoryRecorderItem   |
| STDataMapsProvider               | *N/A*                    | STDataMapProvider       |
| **\[26.1]** STShelfBlock         | *N/A*                    | SupportShelfBlock       |

### Removals
- **\[1.21]** Removed the `sum` and `clamped_number` number providers, as they've been moved to *Reutilities*.
- **\[1.21]** Removed the `set_random_dyes` loot function, as it has been moved to *Reutilities*.
- Removed the following classes in 1.21:
  - ***ClampedNumber***, moved to *Reutilities*;
  - ***CommandHelpList***, moved to *Reutilities*;
  - ***CommandHelpScreen***, moved to *Reutilities*;
  - ***MelonyStudiosHelpCommands***, moved to *Reutilities* as *StudiosHelpCommand*;
  - ***SetRandomDyesFunction***, moved to *Reutilities*;
  - ***STNumberProviders***, as all of its fields have been moved to *Reutilities* under *ReNumberProviders*;
  - ***Sum***, moved to *Reutilities*.

## Tags
### Additions
- **\[26.1]** Added the `#stancements:shows_jukebox_song_tooltip` item tag.
  - Contains the music player from *The Aether II*.
  - Items in this tag show the *actual* vanilla jukebox song tooltip.
- **\[26.1]** Added `#stancements:shelves` as optional entry in `#stancements:support_shelves`, for backwards compatibility with my mods.

### Changes
- **\[26.1]** Renamed the `#stancements:shelves` block and item tags to `#stancements:support_shelves`, to differentiate them from the vanilla shelves.

### References
[^1]: ["5.0.0-beta.5: Inv. Recorder Improvements & Reutilities `1.6.0`"](https://github.com/isabellawoods/Stancements/commit/aa6e05cf69f27b626f7b8365349ba0ff1317c040) (Commit `aa6e05c`) — GitHub, December 11, 2026.
[^2]: ["5.0.0-beta.5: Inv. Recorder & Song Tooltip Improvements"](https://github.com/isabellawoods/Stancements/commit/89c6fcb6b22658f00ccf5262ac3f7069d1571e08) (Commit `89c6fcb`) — GitHub, December 20, 2026.