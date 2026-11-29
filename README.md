# XRemote Plus

A modified version of **XRemote** — the advanced infrared remote app for Flipper Zero by
Sandro Kalatozishvili (@kala13x) — that adds one-click access to the remotes you actually use,
so you don't have to scroll through a huge IR library every time.

## What's new

| Feature | Where | What it does |
|---|---|---|
| **Last Remote** | Main menu (top) | Reopens the last remote you used, straight on the page you last had open (General, Control, Navigation, Playback or Custom). |
| **Auto-Open Last** | Settings | **On** (default): launching the app drops you right into your last remote, ready to use. **Off**: normal main menu. |
| **Favorites** | Main menu | **+ Add Remote** opens the file browser; the picked `.ir` file is saved to your favorites list. Selecting a favorite opens that remote immediately. |
| **Add to Favorites / Remove Favorite** | Bottom of every remote's page list | Toggle the current remote in or out of Favorites. The Favorites list updates immediately. |
| Browser starts at last remote | Saved / + Add Remote | The file browser opens at the folder of the last remote instead of the top of `/ext/infrared`. |

Everything else (layouts, Learn, Analyzer, Edit, custom buttons, alt names) is unchanged from the original.

### Saved data

Stored in `/ext/apps_data/flipper_xremote/`:

- `favorites.txt` — one remote path per line (max 64).
- `last_remote.cfg` — last remote path + last page.
- `xremote.cfg` — original settings plus the new `openLast` key (older config files load fine; the key defaults to On).

## Install

1. Copy `release/flipper_xremote.fap` to `/ext/apps/Infrared/` on the Flipper's SD card
   (with qFlipper, the Flipper mobile app, or an SD card reader). It replaces the stock XRemote.
2. Open **Apps → Infrared → XRemote**.

The prebuilt `.fap` targets **Momentum firmware mntm-012 (API 87.1)**. For other firmware, build from source:

```sh
pip install ufbt
ufbt update --index-url=<your firmware's SDK index>   # e.g. Momentum / Unleashed / official
ufbt                                                  # output: dist/flipper_xremote.fap
```

## Tested

On real hardware (Flipper Zero, Momentum mntm-012): main menu, adding favorites through the
browser, opening a favorite, closing and relaunching (opens straight into the last remote's last
page), the Last Remote button, removing a favorite from inside a remote (list refreshes), and the
Auto-Open Last setting on and off. `tools/flipper_rpc.py` is the small RPC script used to take
screenshots and press buttons from a PC during testing.

## Credits and license

- Original app: **XRemote** © 2023 Sandro Kalatozishvili (@kala13x), GPLv3. The original repository
  (`github.com/kala13x/flipper-xremote`) is no longer online; this version is based on the copy
  distributed in xMasterX's `all-the-plugins` collection (fap_version 1.4).
- XRemote Plus changes © 2026 DaGromflomite, also released under **GNU GPLv3** (see `LICENSE`).
  Modified files carry a "Modified 2026-11-28" notice in their header; `xremote_favorites.c/.h`
  are new.
- The feature idea, requirements, and hardware testing were done by DaGromflomite; the code changes
  were written with the help of Claude (Anthropic's AI assistant).

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY;
see the GNU General Public License for details.
