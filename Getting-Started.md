This getting started will assume that you have learned basics about setting up a project in Godot and have familiarity with Godot folder structures and how to interact with Godot.
# Installing Package
## Step 1: Get Package
Download the latest version of Humanizer from the Releases section. This can be found below:
[Releases](https://github.com/NitroxNova/humanizer/releases)
## Step 2: Unzip Package
Extract the humanizer package into the "addons" folder in the project.
## Step 3: Rename Folder
Rename the folder "humanizer-X.X.X" to "humanizer"
## Step 4: Reload Project
Reload the project. Using "Project>Reload Current Project"  
Under "Project > Project Settings.." make sure both the Humanizer plugin and the HumanizerGlobal are enabled. You may need to reload again if its throwing errors.    

![Screenshot from 2024-10-21 23-01-50](https://github.com/user-attachments/assets/0239df49-403e-4b23-a71e-0bc15ecc5405)
![Screenshot from 2024-10-21 23-01-40](https://github.com/user-attachments/assets/67239d32-2b27-45bf-aa3d-65602e944055)

## Step 5: Add Assets folder
Open the config resource at res://humanizer_global_config.res  
![Screenshot from 2024-10-21 22-57-42](https://github.com/user-attachments/assets/61c55517-fc96-482d-aa48-99c46d1a6ddf)

Open "Paths Config" in the inspector, and press "Add Element" and add the string path of your assets folder. This is where all the equipment files will go. You want this folder outside the plugin so you can update without losing your assets.

![Add Elements](https://github.com/user-attachments/assets/815f8976-3a4a-42c7-affc-db5a28c6189f)

## Step 6: Reload Project
Reload the project. Using "Project>Reload Current Project"

# Ready for Adding Cloths and attachments.
[Adding Equipment](https://github.com/NitroxNova/humanizer/wiki/Equipment)

