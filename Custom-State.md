This engine allow you to make your own custom state

The states must be on `mods/<mods-name>/states/<name-states>.lua` or `mods/<mods-name>/states/<name-states>.hx`

For modify states, you can also do like the same: `mods/<mods-name>/states/<name-classes>.lua` or `mods/<mods-name>/states/<name-classes>.hx`

## Example:
### Modify state:
```lua
-- this code is try to modify the object logoBl on TitleState
-- the code will on mods/<mods-name>/states/TitleState.lua
function onCreate()
   setProperty("logoBl.alpha", 0)
end
```
### Create own states
this is a bit tricky, to do this, try modify one class first

the code try modify is on `mods/<mods-name>/states/TitleState.lua`
```lua
function onUpdate(elapsed)
   if keyboardJustPressed("P") then -- a event will trigger when player press P on title screen
      switchState("myState") -- after pressing P, the game will run like `FlxG.switchState(new CustomState("myState"));`
   end
end
```

after modify the states, after pressing "P", a class will switched

the code on own custom state is on `mods/<mods-name>/states/myState.lua`
```lua
function onCreate()
   makeLuaText("daText", "my Text", 0, 0)
   addLuaText("daText") -- a text will added on `myState.lua`
end
```
### Switch to exists states
```lua
-- this code is allow player to switch to MainMenuState by pressing `P`
-- the code will on mods/<mods-name>/states/TitleState.lua

function onUpdate(elapsed)
   if keyboardJustPressed("P") then -- a event will trigger when player press P on title screen
      switchState("states.MainMenuState") -- after pressing P, the game will run like `FlxG.switchState(new MainMenuState());`
   end
end
```

## Support Classes
Right now, Forreal Engine allow you to modify the exists states such as:
- States: TitleState, MainMenuState, FreeplayState, StoryMenuState