# Search field in the app grid of Sailfish OS

Swipe up from the bottom of the screen: the app grid now has a search field, in its first row when the grid is completely open.

**This is not a new application or a new launcher.** It is a Patchmanager patch for the stock home screen. Your icons, their order and your folders stay as they are, one row lower.

Tested only on the **Jolla Phone (2026)** with **Sailfish OS 5.2.0.23**.

<img src="screenshots/search.png" width="360" alt="Typing auth shows the three authenticator apps">

## What it finds

| You type | It looks in | Example |
|---|---|---|
| a name, or part of it | the name shown under the icon, and the untranslated one | `gal` finds Gallery |
| a keyword | keywords, comment and categories of the desktop file, Android package name | `microsoft` finds Teams |
| what the app does | a built-in French and English word list | `wifi` finds Settings, `radio` finds Sailwave |
| a folder title | the applications inside that folder | |

- Case and accents are ignored: `meteo` finds Météo.
- With several words, all of them must match.
- The best matches come first: name, then start of a word, then the rest.
- **Tap** a result to open it, or press **Enter** to open the first one.
- The keyboard opens only when you tap the field. The field is emptied when the app grid closes.

## Where the field is

<img src="screenshots/partly-open.gif" width="320" alt="App grid opening step by step: the field is below the visible rows, then at the top">

- **Grid completely open**: at the top, above your apps.
- **Grid partly open** (tap on the home screen, or swipe up and hold): below the visible rows of apps. The grid also settles on a whole number of rows, so that no row is cut.
- **While you move icons**: at the top.

## Install

You need [developer mode](https://docs.sailfishos.org/Support/Help_Articles/Enabling_Developer_Mode/) and [Patchmanager](https://openrepos.net/content/patchmanager/patchmanager) 3.x.

1. As root (`devel-su`), copy the `patch` folder to `/usr/share/patchmanager/patches/bigbob.fun-launcher-search/` (it must contain `patch.json` and `unified_diff.patch`).

   In a terminal on the phone, open a root shell with `devel-su`, then:

   ```
   mkdir -p /usr/share/patchmanager/patches/bigbob.fun-launcher-search && cd /usr/share/patchmanager/patches/bigbob.fun-launcher-search
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-launcher-search/HEAD/patch/patch.json
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-launcher-search/HEAD/patch/unified_diff.patch
   ```
2. In Settings → Patchmanager, apply **Search field in the app grid (bigbob.fun)**.
3. Restart the home screen. This closes the open applications.

To update, unapply the patch, replace the two files, apply it again and restart the home screen.

To uninstall, unapply the patch in Patchmanager and restart the home screen.

## Add your own keywords

The word list is `searchAliases`, in `Launcher.qml`. Each line is a desktop file name without `.desktop`, or an Android package name in lower case, followed by its keywords in lower case without accents.

## Limits

- Not tested in landscape or on other devices.
- The field is hidden if you enabled the experimental launcher clock (`/desktop/sailfish/experimental/launcher_clock_visible`), which uses the same row.
- The added texts are in French when the phone language is French, in English otherwise.
- Do not apply it together with [Launcher Search List](https://forum.sailfishos.org/t/patchmanager-patch-app-list-and-search/32582) by SomethingElse: both change the same files. That patch adds a separate, alphabetical search page with pinned apps; this one only adds a field to the grid.

## Files modified

`Launcher.qml` and `LauncherGrid.qml`, in `/usr/share/lipstick-jolla-home-qt5/launcher/`.

## See also

[Topic on the Sailfish OS forum](https://forum.sailfishos.org/t/38477): questions and feedback.

## Licence

My changes: BSD 3-Clause, see [LICENSE](LICENSE). The context lines inside `unified_diff.patch` come from Jolla's files and remain under their original licence (proprietary, © Jolla Ltd.).

---

*(Written with help from Claude Code; tested and checked by me.)*
