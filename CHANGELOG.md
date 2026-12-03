# Changelog

## 1.6.2

- Home Assistant 2026.12 / Custom Sidebar 18: the example `custom-sidebar-config.yaml` notes that Custom Sidebar 18 needs Home Assistant 2026.12 or later and is loaded as `/hacsfiles/custom-sidebar/custom-sidebar-plugin-public.js` in `frontend` → `extra_module_url`. An old entry with `custom-sidebar-plugin.js` gives a 404 and the Start menu sidebar loses its look (Start title with clock, hover colour, extra lines under the entries). Nothing in the theme or the modules had to change for 2026.12 or UIX 9.2.

## 1.6.1

- Pickers in settings rows (Profile: Theme, Language, Time zone, number/date/time formats, first weekday): a single-line XP combo box, 230 px wide and right-aligned, with the ▼ button inside the sunken field. No second label inside the field and no × (the label is already on the left). Home Assistant 2026.11 rebuilt `ha-combo-box-item` without `md-list-item`, so the old height and padding variables no longer applied: the theme picker was 56 px high with the × on top of the arrow.
- All other pickers (entity, action, device …) use the new `--ha-combo-box-item-*` variables too, and lose the field's own white background, right padding and underline that showed beside the sunken frame.
- New colour icon for `mdi:home-heart` (the HAFS app) after the app's own logo: a tile half green, half slate, with a white house, a dashed middle line, an apple on the left and a dumbbell on the right. Start menu, taskbar and desktop show it.

## 1.6.0

- Shared Start menu file: HomeAssistantXP and HomeAssistant95 can share one menu file, `/config/www/ha-startmenu.json`. Load order, lowest first: `ha95-startmenu.json`, `ha-startmenu.json`, `xp-startmenu.json`; a later file wins for menus with the same ID. Existing files keep working unchanged.
- A new install copies the example menu as `ha-startmenu.json` (only if neither it nor `xp-startmenu.json` exists). *Add new start menu entries* updates the shared file if there is one, otherwise your own.

## 1.5.10

- Marketplace: the ⋮ buttons in the rows and the collapse buttons of the groups (Update available, Installed) are 28 px like on the settings pages instead of 48 px. The Marketplace is its own panel, so the settings rule did not reach it; `xp-panels.js` (option "Fine tuning") now sets the size there.
- German README: the Marketplace button is called *Über Link hinzufügen*.

## 1.5.9

- Home Assistant 2026.11 has HACS built in as the **Marketplace**. The default Tools menu of the start menu gets a *Marketplace* entry next to *Apps* (`/marketplace`, icon `mdi:store`). Existing menu files are not changed; *Configure → add new start menu entries* adds it, and an entry for `/hacs` already in the file counts as the same one.
- Menu entries for `/marketplace` or `/hacs` open whichever of the two panels exists, so old `/hacs` entries keep working on 2026.11 and the new entry works on older versions with HACS.
- New colour icon for the Marketplace in XP style: a shop with a blue sign, red and white awning, shop window and door. Start menu, taskbar and desktop show it for `mdi:store` / `mdi:storefront`.
- README and docs describe installing from the Marketplace (*Settings → Marketplace → Add from link*); the HACS way stays for versions before 2026.11.

## 1.5.8

- New colour icon for [tHAsk](https://github.com/Schumey/tHAsk) in XP style: the three bars for day, week and month on a Luna blue tile, the day ticked off with a green check. Start menu, taskbar and desktop show it for the sidebar icon `thask:logo`.
- Colour icon aliases can name the full icon with its prefix (`thask:logo`), so a generic name like `logo` from another integration does not pick it up.

## 1.5.7

- `xp.css` is now loaded with the version parameter like the scripts. Before, browsers kept an old copy after an update, so changes to it (such as the dialog font in 1.5.6) only showed after clearing the cache.
- Tabs on settings pages and under the Developer tools title bar stand on a dark base line: inactive tabs sit on it, the active one covers it and runs into the page. Before they floated 1–2 px above a white line. Tab labels use the theme font at 13 px instead of Roboto 14 px.

## 1.5.6

Review pass over settings pages and dialogs:

- Settings tabs (Devices & services, Automations & scenes, Areas …) and the Developer tools tabs are Luna tabs like the dashboard tabs: rounded top, light gradient, the active one with the orange line. They were still the square Windows 95 tabs.
- The min/max/close buttons in the small title bar above those tabs were cut off at the bottom; they are scaled to the bar now.
- Automation, script and scene editors (and traces) get the XP title bar like the other sub pages.
- Dialogs such as "Add trigger" used Roboto: Home Assistant sets it on `body`, and dialogs sit above the app. `body` now uses the theme font.
- Accent buttons no longer turn teal on hover; filled and accent buttons get the orange XP hover frame. In toggle groups ("By target" / "By type") the selected button is pressed in.
- Text fields on settings pages and in dialogs (name, entity ID, to-do input …) are white XP fields instead of Material fields with an underline.
- Tile features: mode bars (e.g. heating modes) are rows of XP buttons with the selected one pressed in, and target temperature −/+ is a white field between two XP buttons. The mode bar in more-info dialogs looks the same.
- More-info sub views: the back button is coloured like the minimize button instead of the red close button. New palette variable `xp-title-button` per variant.
- To-do list cards without a title are group boxes, not window frames without a title bar.
- Tab groups everywhere (card editor "Configuration / Visibility / Layout", badge picker) lose Home Assistant's blue underline and get the Luna tabs.
- Logbook: icons without the tinted circle behind them, like the tile icons.
- Map: the people/zones list is a raised XP panel with Luna tabs instead of a floating Material sheet with a pill switch; zoom buttons and the "fit"/"follow" buttons are single XP buttons, aligned in one column.
- Media page: the playback progress is an XP trackbar instead of a round Material slider.

## 1.5.5

- Timeflow card: the progress bar (classic and compact style) and the progress ring are green like Windows XP progress bars (`--xp-progress`), not in the selection colour.

## 1.5.4

- Dashboards scroll again on wide windows. With the taskbar on, the page got a fixed height above 870 px; dashboards scroll the whole document, so everything below the first screen was unreachable. Dashboards now keep their natural height (settings pages and iframe panels still get the fixed one).
- Timeflow card, compact style: an XP button like the tiles next to it instead of a window frame without a title, and the progress ring became a block progress bar under the text, which leaves room for the title.
- Glance cards without a title are group boxes like the sensor or entities card, not a window frame without a title bar.

## 1.5.3

- Helpers page: the table filled only the top third of the window. The page is a block without its own height, so the table's `height: 100%` measured only its content; the list pages now take the full height themselves.

## 1.5.2

- Pages with a fixed app bar (Developer tools and other settings pages) no longer run under the taskbar: they set `height: 100vh` themselves, so the end of a long page and the bottom scrollbar arrow were hidden. The app bar is now the window height minus the taskbar (`--xp-taskbar-height`, set by the taskbar module, 0 without it).

## 1.5.1

- Screensaver with new motifs: **Bliss** (blue sky with drifting clouds over the green hill), **Mystify** (two colour-changing polygons with a trail, replaces the 3D pipes) and a smoother star field. Drawn at the screen's pixel density instead of the coarse pixel look; the clock overlay has a soft shadow.
- `mode` in `xp-startmenu.json` takes `bliss`, `mystify`, `stars` or `random`. The old value `pipes` still works and shows Mystify; `logos` (and the short-lived `flag`) is gone and picks a random motif.

## 1.5.0

- Sidebar: hovering an entry no longer turns it black with invisible text when the Custom Sidebar config from HomeAssistant95 is used. The theme now defines the `ha95-*` variables as aliases of the `xp-*` colours, so HA95 configs pick up the XP colours (the sidebar title also gets the title bar gradient).
- Dashboard header: no more empty button box on the left when the sidebar is docked. The button face now sits on the inner icon button, so the menu button only shows when it has an icon (phone, hidden sidebar).
- Settings pages with tables (entities, devices, automations, helpers …): only one scrollbar. The table is as tall as the window content instead of `100vh`, which ignored the space taken by the taskbar.
- Cards without a title bar (weather, entity, gauge, thermostat, untitled entities and graph cards …) and all cards on the settings and profile pages are drawn as a slim XP group box instead of a window frame without a title. Cards with a title keep the window look. New palette variable `xp-panel`.
- Sub pages (Profile, Logs, System, Info, area/device/integration pages, backups, apps …): the header is an XP title bar with a 3D back button instead of a flat strip in the sidebar colour.
- "All Programs" in the Start panel opens upwards, bottom-aligned with the entry like in XP, and no longer covers "Log Off" / "Restart".
- Taskbar: one button per area (dashboard, Settings, Profile …) instead of one per URL, each with the panel icon. On phones (under 600 px) only the active button is shown, so it stays readable. The clock switches exactly on the minute (before up to 15 s late).
- Select buttons ("Mode" in the thermostat dialog, select features on tiles) are XP buttons with the orange hover ring.
- Olive: button, field and default-button borders in olive green instead of Luna blue. Olive and Silver: the first graph line uses the theme colour instead of blue.

## 1.4.5

- Two-column Start menu: it closes again. The Start button now toggles it; before, the click outside handler closed it on press and the click opened it again.

## 1.4.4

- Menu button in the header (phone view): fixed size 24×22 and the icon centred in the button instead of sitting at the bottom.

## 1.4.3

- Shortcut cards (for example "Settings & Diagnostics") look like the other tiles (XP button) instead of a framed window.

## 1.4.2

- Title buttons (minimize, maximize) take the colours of the theme: olive, silver and noir no longer show blue buttons in the window title. The close X is bolder.
- Dialogs without their own theme rule (calendar entries, the options dialog of the integration): close button is the red XP button with a bold white X, the toolbar buttons (help) are flat.
- The scrollbar in dialogs sits inside the window frame instead of over it.
- Markdown cards without a title, and button-card / mushroom cards, look like the other tiles (XP button) instead of a framed window.

## 1.4.1

- Close buttons of dialogs (info dialog, update dialog, editors): bold white X on the red button; before, the icon colour of the inner button stayed black.
- Dialog footer (update dialog): the slotted footer is reset to the full window width, no offset, so it no longer sticks out of the frame.
- Brand icon: Luna title bar and window frame drawn as one piece, with a small house, title text and larger title buttons.

## 1.4.0

- Two-column Start menu like Windows XP: the Start button of the taskbar opens a panel with a blue header (user name and picture), the pages of the sidebar on the left, Settings, Developer tools, Profile, "Check for updates" and "Run ..." on the right, "All Programs" with the fly-out menus from `xp-startmenu.json`, and "Log Off" / "Restart" in the footer. Lists, user name and programs can be set under `start_panel` in `xp-startmenu.json` (`pinned`, `places`, `programs`, `user`); `"taskbar": { "start_panel": false }` keeps the old behaviour (Start toggles the sidebar).
- New menu action `logoff` (with confirmation).
- The brand icon shown in HACS and Home Assistant is redrawn in Windows XP style (Luna window with house) instead of the Windows 95 window.

## 1.3.4

- Dialogs with a footer (for example the update dialog): the window frame lies above the footer again, the footer fills the window width and the window has a solid face colour, so the frame is closed at the bottom and no footer sticks out over the frame.

## 1.3.3

- Taskbar: the blue edge in front of the tray is a neutral dark edge, taskbar button borders are neutral black shades, so no blue shows in the olive, silver and noir themes.

## 1.3.2

- View tabs look like Luna tab pages: rounded top corners, light gradient, a taller active tab with a two-line orange top edge, orange edge on hover.

## 1.3.1

- Sidebar: the selected entry is a solid selection-colour bar with white text (it was a white block with invisible text).
- Dialogs: close buttons (info dialog, confirmation dialogs, edit dialogs) are red XP buttons; the toolbar buttons below the title bar are flat with an XP hover instead of angular raised boxes.
- Drop-down arrow of select fields and the calendar button are Luna-style tinted buttons; header bar buttons have rounded corners.

## 1.3.0

- Luna details: orange hover ring on buttons, tiles and button cards, blue default-button glow on dialog actions, view tabs with rounded top corners and an orange line on the active tab, red close button in the notification drawer.
- Smooth check marks (check boxes, panels) and a smooth history icon in card headers instead of pixel masks.
- The busy cursor is the blue XP ring instead of the hourglass; text is no longer drawn without smoothing in clock, Minesweeper and Solitaire; screensaver logos use XP colours.
- New palette variables `xp-hot` (hover, active tab) and `xp-glow` (default button).

## 1.2.2

- Start menu: the fly-out menus now also work with the attribute `data-ha95-menu` and the file `/config/www/ha95-startmenu.json` from HomeAssistant95 (menus of both files are merged, `xp-startmenu.json` wins). Icons named `ha95:` keep working.
- Icon buttons in cards (for example the three dots of a light card) are flat with an XP hover instead of an angular raised frame; inside the media card the round buttons no longer have a square border.
- The pixelate icon option is gone (it made every other icon blocky); old settings behave like "replace" or "add".
- Two-tone icons have a stronger fill.

## 1.2.1

- Taskbar buttons, active buttons, tray and taskbar text follow the theme (`xp-task-btn`, `xp-task-btn-on`, `xp-tray`, `xp-taskbar-text`): olive, silver, Royale Noir and dark no longer show blue buttons.

## 1.2.0

- Media card in the style of Windows Media Player 8: blue-violet skin (`xp-mp-skin`), black display with the title, thin silver seek bar with a round thumb, round silver-blue buttons and a big blue play button.

## 1.1.1

- Fixed the title bar buttons: the minimise, maximise and close glyphs were all drawn on the first button.
- Tile and button cards look like XP buttons (face gradient, raised border, rounded corners) instead of getting the blue window frame.
- The blue window frame of section windows, the timeflow card and dialogs now has rounded top corners like the title bar.

## 1.1.0

- New XP icons: about 90 coloured vector icons for the start menu, taskbar and desktop (generated by `tools/color_icons.py`, preview with `--sheet`), replacing the Windows 95 pixel icons.
- The monochrome `xp:` icon set is now rendered as smooth outlines (the pixel grids are traced and smoothed at runtime) instead of hard pixels.
- Title bars use Trebuchet MS with a soft text shadow, the Home Assistant logo in update rows is a smooth vector.

## 1.0.1

- Renamed the display name "HA XP" to "HomeAssistantXP" (integration and themes, e.g. "HomeAssistantXP Olive"). Domain `xp` and the `xp-*` variables are unchanged.

## 1.0.0

- First release: Windows XP (Luna) design for Home Assistant, built from [ha-theme-kit](https://github.com/Schumey/ha-theme-kit) with the features of HomeAssistant95.
- Themes: HomeAssistantXP (Luna blue), Olive, Silver, Royale Noir, Dark, Auto.
- Blue window frame with rounded top corners, Luna title bar gradient, min/max/close buttons, XP buttons, fields, progress bars (green blocks), check boxes, scrollbars.
- Modules: start menu (sidebar), taskbar with green Start button, clock and calendar, panels, desktop icons, screensaver, Minesweeper, Solitaire, retro pixel icons.
