layered skin textures - skin, wrinkles, freckles, lips mask ect, current skin textures dont work well with different skin tones 

move macros and default body into main plugin so it "works" standalone for asset library

look at material import changes - https://github.com/NitroxNova/humanizer/issues/48  

look into vrm export - https://github.com/NitroxNova/humanizer/issues/36

look into godot humanoid and motion tracking - https://github.com/NitroxNova/humanizer/issues/30 https://github.com/GuilhermeGSousa/godot-motion-matching  

look into xr animation - https://github.com/NitroxNova/humanizer/issues/23  

fix the female casual outfit to use original scales, was exported incorrectly

make skeletons modular - will require generating weights in main program instead of importer (do we still want to cache these? will test)

might remove the resource caching, since godot has its own built in, and from the registry as well (so its just paths not the whole resource) - ideally we would have as little loaded in ram as possible since a multiplayer game will have many other processes running that will need those resources


----------------------------- DONE --------------------------------  
  
fix race normalizing - https://github.com/NitroxNova/humanizer/commit/a2c2b4a5e3a1f06f660d7dce911a0217ef4ddcec

 