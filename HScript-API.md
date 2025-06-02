* `addHaxeScript(name:String)`: added a script and run them on the current scripts we want, for example:
```haxe
/// script need to add: mods/my-mods/hi.hx
function createMe() {
     var box:FlxSprite = new FlxSprite(0, 0);
     box.makeGraphic(128, 128);
     box.scrollFactor.set();
     add(box);
}

/// script will use: mods/my-mods/scripts/retrback.hx
function onCreate() {
     var scriptHi = addHaxeScript("hi"); // will get the scripts `hi.hx`
     scriptHi.createMe(); // a box will being created
}
```
> `addHaxeScript(name:String)` can only get the function only!

#### Thing just put there for no reason
* `createRuntimeShader(shaderName:String)`: Create a shader
* `initLuaShader(name:String, ?glslVersion:Int = 120)`: Preloaded a shaders to run