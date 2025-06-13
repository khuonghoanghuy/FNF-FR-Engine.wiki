This pages might unfinished, but here is the full scripts call back and scripts variable can only work for some classes

Scripts classes should be places on `mods/<your-mods>/states/` or `mods/states/`

| State           | Script Name | Call Functions                      | Variables   |
|-----------------|-------------|-------------------------------------|-------------|
| **Title State** | `TitleState.hx` | `onStartIntro()`<br>`onStartIntroPost()` | `sickBeats` (Int) |
| **Main Menu State** | `MainMenuState.hx` | `onChangeItem()`                    |             |
| **Free Play State** | `FreeplayState.hx` | `onChangeSelection()`<br>`onChangeDiff` |             |
| **Story Menu State** | `StoryMenuState.hx` | `onChangeDifficulty()`<br>`onChangeWeek()` |             |