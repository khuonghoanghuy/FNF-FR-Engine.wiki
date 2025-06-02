* `switchState(name:String)`: Switch to the custom states or exists states, for example:
```lua
function onUpdate(elapsed)
    if keyboardJustPressed("P") then
       switchState("myCustomState") -- will switch to myCustomState when exists on mods/<name-mods>/states/myCustomState.<can be lua or hx>
    end
end
```
Or even you can also switch to the exists source state like:
```lua
function onUpdate(elapsed)
    if keyboardJustPressed("P") then
       switchState("states.TitleState") -- will switch to Title State
    end
end
```