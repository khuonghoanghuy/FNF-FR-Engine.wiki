* `switchState(name:String)`: Switch to the custom states or exists states, for example:
```lua
function onUpdate(elapsed)
    if keyboardJustPressed("P") then
       switchState("myCustomState") -- will switch to myCustomState when exists on mods/<name-mods>/states/myCustomState.<can be lua or hx>
    end
end
```
> `switchState(name:String)` can only switch onto custom state only!