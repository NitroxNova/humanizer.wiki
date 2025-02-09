This getting started will assume that you have learned basics about setting up a project in Godot and have familiarity with Godot folder structures and how to interact with Godot.
# Installing Package
## Step 1: Get Package
Download the latest release for Humanizer version 2 (Godot 4.3) from the Releases section. This can be found under
[Releases](https://github.com/NitroxNova/humanizer/releases) . For version 3 (Godot 4.4, under development), you will also need the [Humanizer Assets](https://github.com/NitroxNova/humanizer_assets) also placed in the addons folder, and renamed to "humanizer_assets".  
## Step 2: Unzip Package
Extract the humanizer package into the "addons" folder in the project.
## Step 3: Rename Folder
Rename the folder "humanizer-X.X.X" to "humanizer"
## Step 4: Enable Plugin
Under "Project > Project Settings.." and enable both the Humanizer plugin and the HumanizerGlobal (if they arent already). You may need to reload the project before or after this step, if things arent working.   

![Screenshot from 2024-10-21 23-01-50](https://github.com/user-attachments/assets/0239df49-403e-4b23-a71e-0bc15ecc5405)
![Screenshot from 2024-10-21 23-01-40](https://github.com/user-attachments/assets/67239d32-2b27-45bf-aa3d-65602e944055)

## Step 5: Test  
Open the addons/humanizer/scenes/tests/character3d.tscn and run it, or the stress_tester in the same folder. It should look something like this:  
![Screenshot from 2025-02-07 23-11-43](https://github.com/user-attachments/assets/0b9107ea-0f42-48cc-82ed-6bcc8b0dae60)
![Screenshot from 2025-02-07 23-11-26](https://github.com/user-attachments/assets/360034ce-746c-452e-8bd4-1018230dab6b)
  
You can also open up the [Authoring Scene](Authoring-Scene) in the editor, if youre using version 2 

# Changing the Config
- version 2 [Global Config](Global-Config)
- version 3 [Project Settings](Project-Settings)


# Ready for Adding Cloths and attachments.
[Adding Equipment](Equipment)

