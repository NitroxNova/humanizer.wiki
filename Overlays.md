# Overlay Config
A Humanizer Material Config contains an array of overlays. These work like layers in photoshop, where each image is stacked on the previous.  
  
![humanizer_material_config](https://github.com/user-attachments/assets/b2dac0de-ebd7-476a-a45d-4f4d0be7271e)

Each overlay can have an albedo texture path, albedo color, normal texture path, ambient occulsion texture path, and an offset. more will be added in the future.  
## Color
Overlays are used on the eyeballs to change the iris color.  
![overlay_config](https://github.com/user-attachments/assets/7b4690cd-9831-4b4c-8a46-0caa0f690b71)
![blue_eyes](https://github.com/user-attachments/assets/b1eebdcc-a943-4791-b5ab-4088bcdd0b13)

you can click on the colored box to select a new color. Then hit 'Update Material' if you're in the editor and the eye color changes. See that it only affects the left eye.  
 
## Offset
You can change the starting position of the overlay using 'offset'. This is used for the black_eye and wings_tattoo in the humanizer/data/assets/overlay_examples, notice that the png is smaller than the skin texture. This does not work like projection, if you move it around you will see the texture gets distorted. 

![Screenshot from 2024-10-17 12-41-29](https://github.com/user-attachments/assets/cc23f8e6-6d56-43a1-ae10-35490e65bdc2)
![Screenshot from 2024-10-17 12-41-47](https://github.com/user-attachments/assets/47ccbca0-0c3c-4713-9424-9f3b03d3b6dc)


