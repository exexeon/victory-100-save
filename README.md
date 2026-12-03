# 100% Save for VIctory (converted from PS5)

A **100% completion** save for the Xbox Series build running under
[VIctory](https://github.com/Marvisak/VIctory) and its forks (VIctory-NVIDIA and others), on Windows.

This is the **first working PS5 → Xbox/VIctory save conversion**: a decrypted PS5 save was
re-packed into the Xbox save container (compressed, encrypted and checksummed the way the
game expects) and then loaded and re-saved by the game itself under VIctory.

## What's in it

| Slot | Name in game | Progress |
|---|---|---|
| `SARC0000` | The End of the Road | 100% |
| `SARC0015` | (Autosave) The End of the Road | 100% |

- Completion: **100%**, story finished (last mission: *The End of the Road*)
- Both slots were written by the game itself after loading the converted save, so they pass all
  of its own integrity checks.

> [!NOTE]
> **The name shown in the load menu may not match.** The game can list these slots under a
> different, default save name rather than "The End of the Road". That's expected: just load the
> slot, and the 100% progress is there.

## Install

1. Close VIctory.
2. **Back up** your own saves first:
   `%LOCALAPPDATA%\victory\data\7952987A\saves\`
3. Copy the two `SARC…` folders from this repo's
   `saves\0009000000000001\00000000-0000-0000-0000-00007952987a\`
   into the same folder under `%LOCALAPPDATA%\victory\data\7952987A\saves\`.
   (This replaces your own `SARC0000` / `SARC0015` slots if you have them - back up first.)
4. Start VIctory and load **The End of the Road**.

> [!NOTE]
> **Your save folder may be different.** The path above is VIctory's default. Forks, other
> launchers, a custom data folder (for example `VICTORY_DATA_DIR`, or `data_dir` in a config file)
> or another Windows user can all put saves somewhere else. If the folder isn't there, start the
> game once, save, and copy the slots next to the save folder it creates. Inside each `SARC…`
> folder, the files `0` and `1` are the save itself.

Leonida / mandy (a VIctory descendant) uses the same format under
`%LOCALAPPDATA%\leonida\data\7952987A\saves\`.

## Credits

- **Original save:** the PS5 100% save
  *"Сохранение на 100% для PS5 (все три …)"* (`sokhranenie-na-100-dlja-ps5-vse-tri`),
  by its original author. All of the progress is theirs.
- **PS5 → Xbox/VIctory conversion:** [exexeon](https://github.com/exexeon)

## Notes

- Contains no game files, executables or keys: only save data.
- Personal use. Not affiliated with the game's publisher or with VIctory.
