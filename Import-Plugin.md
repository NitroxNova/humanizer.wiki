# Introduction
Humanizer_import is a plugin for Godot that allows the creation of humanizer asset packs. In Humanizer 3.0 assets such as shapekeys, bodies, equipment, cloths, hair, and skins are loaded at run time from zip files. The humanizer_import plugin is a tool that converts the Make Human assets to humanizer compatible format. The plugin has been separated from Humanizer core to help make humanizer more maintainable. 

## New Asset workflow for 3.0
Obtain Make Human Asset ([From The community](http://www.makehumancommunity.org/content/user_contributed_assets.html) or create your own)
Import Asset into a "humanizer_import" project
Export zip pack containing any desired assets 
Import zip pack into your main Humanizer game assets in one folders defined in your project settings in the "assets import paths" array. By default these are the import folders:
* res://addons/humanizer_assets
* user://humanizer
* res://humanizer
* res://addons/humanizer/data/assets

reload your game to load the new options

# Installation Process
Humanizer v3 and Import Plugin Require Godot 4.4 or higher
Create a new project in godot specific for importing creating asset packs
Install humanizer Version 3 to the new project (all files in res://addons/humanizer  Rename them to remove any version numbers)
Install humanizer_import to the new project (all files in res://addons/humanizer_import  Rename them to remove any version numbers)
  
![Screenshot from 2025-02-01 19-33-02](https://github.com/user-attachments/assets/65509474-27bb-49a0-93c3-f68e45063574)

  
just ignore any warnings and errors, make sure the humanizer and humanizer_import plugins are enabled (can manually toggle) and the humanizer global is also loaded  

![Screenshot from 2025-02-01 19-04-49](https://github.com/user-attachments/assets/bd6f173d-b98b-4194-a0a2-5d0c2c527d98)
![Screenshot from 2025-02-01 19-04-54](https://github.com/user-attachments/assets/c9ffede1-4c2b-41e2-bed5-76c4bbbff502)


This plugin handles all the mhclo, mhmat, target jsons, and fbx animations from mixamo, turns them into Resource files that humanizer can use. If you want an example of how i have the system assets set up, you can look at the [humanizer import environment](https://github.com/NitroxNova/hz_import_environment) . It is not necessary for you to use this project to create your own assets, its just so i have an archive in case the system assets need to be regenerated.  

# Setting up Import Folders

Best practice is to sett up the following folders for importing
* res://data/input/equipment
* res://data/input/material
* res://data/input/animation
* res://data/input/target 

![Screenshot from 2025-02-01 19-03-04](https://github.com/user-attachments/assets/21c32cfe-9cd5-4915-ab72-3449797d27b4)
## Setting up Automatic Equipment Imports


To enable automatic imports of equipment you need to define a relationship between folders and slots. This can be configured in project settings, humanizer Import>Slots Folder Config

The schema here is as follows (& before a string represents a StringName, {} is a dictionary, [] is an array, ALLCAPS words are to be user defined,True is a boolean value that is true)

&FOLDERNAME:{&slot:[SLOTNAME]}

![simple_slot](https://github.com/user-attachments/assets/7c21108d-1d19-4b63-b331-c2f4bba20546)

If your folder contains both left and right files. The asset name should start with "left" or "right". The schema for an import folder with left and right is below

&FOLDERNAME:{&slot:[SLOTNAMELEFT,SLOTNAMERIGHT],&left_right:True}

![left-right](https://github.com/user-attachments/assets/960b5170-ed0d-4e3e-bbc3-0ac4f6f885d6)

The folders must be placed in the following locations

res://data/input/equipment/FOLDERNAME

![image](https://github.com/user-attachments/assets/6dfb5c03-69ab-49ed-a3ae-c063076f91b8)


## Defining New Slots

New slots can be defined for either the body or clothing in the humanizer project settings. The schema for slots is as shown below (& before a string represents a StringName, {} is a dictionary, ALLCAPS words are to be user defined)

&Body Parts:{SLOTNAME:DISPLAYNAME}

&Clothing:{SLOTNAME:DISPLAYNAME}

![image](https://github.com/user-attachments/assets/6cabfdfd-0b7b-4f9d-b804-e17eaba92db1)

# Importing Assets

## Importing Targets (shapekeys)

Shapekeys are saved in "groups" that are defined by the folder the shapekeys are put in. These groups are set up by the folder structure.
res://data/input/GROUPNAME

Place all files you want grouped into the same folder and the select Project>Tools>Humanizer Import>Targets 

![image](https://github.com/user-attachments/assets/ae5b77b3-65d3-42a5-b9fa-0bcc1ada6727)

The browse for the folder and select "Generate" This will import all targets in that folder.

## Importing Equipment (clothing or body parts)

### Importing Manually

Importing manually can be done asset by asset, HOWEVER this may be overwritten if import all is selected from the menus select Project>Tools>Humanizer Import>Equipment>Manual Import

![image](https://github.com/user-attachments/assets/a6f08947-596b-4e78-bf1f-21349d490b81)

Select the MHCLO file. If the MHCLO file is in an automatic place where slots are selected these will be automatically filled in, you can change the material ID and Display names as needed, set attachment points ECT

### Bulk Importing

If all of your assets are properly stored in folders matching the "setting up automatic equipment imports" then simply select  Project>Tools>Humanizer Import>Equipment>Import All

![image](https://github.com/user-attachments/assets/e4b69f99-b7e9-4275-896c-aba226540b9f)

## Other Imports

From the Project>Tools>Humanizer Import menu, you can find all of the asset import functions.  
![Screenshot from 2025-02-01 19-08-40](https://github.com/user-attachments/assets/e2e51f16-19a5-48f4-b9e6-2c7293a600df)
  


