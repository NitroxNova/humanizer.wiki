## Getting Files
Clothing and body parts can be imported from makehuman assets, makeclothes or mpfb2 export  

For more info on creating clothes (has now been integrated into mpfb2, but mostly still applies)  
- https://static.makehumancommunity.org/assets/creatingassets/makeclothes/introduction.html
  
once you have the .mhclo, .obj and any relevant texture images, place these files in the assets/clothes or assets/body_parts folder
## Choosing a Bone for attachment point for the .mhclo
For humanizer to know where to attach the .mhclo file a tag is required. The tag can be added to a .mhclo by editing the the .mhclo with any text editor. valid tags are related to the Bones on the model, these include:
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
|Tongue| Places the mesh inside the Mouth|
|Teeth| Places the mesh inside the Mouth|
|Hips| Places the mesh around the hips|
|Chest| Places mesh around the body|
|LeftHand| Places mesh around the Left Hand|
|RightHand| Places mesh around the Right Hand|
|Head| Places mesh around the body|

Other bones can be used, these are commonly used bones.

## Adding Tag To file
After the basic info, add a line with "tag BONENAME" replacing "BONENAME" with the selected bone form above.
NOTE: Adding more tags will cause the object to take up both slots.

