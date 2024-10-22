## Getting Files
Clothing and body parts can be imported from makehuman assets, makeclothes or mpfb2 export  

For more info on creating clothes (has now been integrated into mpfb2, but mostly still applies)  
- https://static.makehumancommunity.org/assets/creatingassets/makeclothes/introduction.html
  
once you have the .mhclo, .obj and any relevant texture images, place these files in the assets/clothes or assets/body_parts folder
## Adding Slots to the .mhclo
Humanizer uses slots to determine what equipment can be worn at the same time. One piece of equipment can take up multiple slots. if you equip a pair of pants, it will remove the existing pants or skirt. The same applies to body parts (hair, eyes..). You will need to open the .mhclo with a text editor and add the tags like so:  
![Clothing_Tags](https://github.com/user-attachments/assets/e68ed6db-5194-4988-b4b7-7c7a88366abb)  
These are the default body part tags, but you can add more in the [global config settings](Global-Config):  
  
|Tag| Location|
|----|--------|
|Body | This is the entire body base mesh|
|RightEye | Places the right eye on the model|
|LeftEye| Places the Left Eye on the model|
|RightEyeBrow| Places the mesh above the Right Eye|
|LeftEyeBrow| Places the mesh above the Left Eye|
|RightEyelash| Places the mesh on the Right Eyelid|
|LeftEyelash| Places the mesh on the Left Eyelid|
|Hair| Place the top of the head|
|Tongue| Place the mesh inside the mouth|
|Teeth| Places the mesh inside the Mouth|

and the tags for the clothes, these correspond to the assets/clothes folder  

|Tag| Location|
|----|--------|
|Head| Places mesh around the body|
|Eyes| Places the mesh around the hips|
|Mouth| Places mesh around the body|
|Hands| Places mesh around the Left Hand|
|Arms| Places mesh around the Right Hand|
|Torso| Places mesh around the Right Hand|
|Legs| Places mesh around the Right Hand|
|Feet| Places mesh around the Right Hand|

If you need more slots, simply add them to the HumanizerGlobal scene  

## Adding Bones To file  

![rigged_pony_down](https://github.com/user-attachments/assets/1dc9d3ec-2ccd-4ac1-beb8-75e4fb627704)
![pony_tail_fly](https://github.com/user-attachments/assets/0ffa10f0-394c-46a0-a853-13c36e84c3a6)

If youd like to attach bones to the equipment, you'll need to follow the steps for [Rigging Equipment](Rigging-Equipment)

