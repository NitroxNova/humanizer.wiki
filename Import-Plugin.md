Humanizer v3 and Import Plugin Require Godot 4.4 beta  

You should have your import environment separate from you game dev environment. Assets are packaged in zip files, so you can just drop them into your main project once generated. But if you need to change or update anything, its good to keep the original files. you will need to have the [humanizer](https://github.com/NitroxNova/humanizer) Version 3 (current) main plugin and the [humanizer_import](https://github.com/NitroxNova/humanizer_import) plugin in the addons folder. Rename them to remove any version numbers, the folders need to be named exactly 'humanizer' and 'humanizer_import'. You Do Not Need the humanizer_assets, as they wont be loaded anyway.  
  
![Screenshot from 2025-02-01 19-33-02](https://github.com/user-attachments/assets/65509474-27bb-49a0-93c3-f68e45063574)
  
just ignore any warnings and errors, make sure the humanizer and humanizer_import plugins are enabled (can manually toggle) and the humanizer global is also loaded  
![Screenshot from 2025-02-01 19-04-49](https://github.com/user-attachments/assets/bd6f173d-b98b-4194-a0a2-5d0c2c527d98)
![Screenshot from 2025-02-01 19-04-54](https://github.com/user-attachments/assets/c9ffede1-4c2b-41e2-bed5-76c4bbbff502)
  
This plugin handles all the mhclo, mhmat, target jsons, and fbx animations from mixamo, turns them into Resource files that humanizer can use. If you want an example of how i have the system assets set up, you can look at the [humanizer import environment](https://github.com/NitroxNova/hz_import_environment) . It is not necessary for you to use this project to create your own assets, its just so i have an archive in case the system assets need to be regenerated.  
  
You'll need to create a data > input folder in the root of your project, with subdirectories for equipment, material, animation, target etc  
![Screenshot from 2025-02-01 19-03-04](https://github.com/user-attachments/assets/21c32cfe-9cd5-4915-ab72-3449797d27b4)


From the Project>Tools>Humanizer Import menu, you can find all of the asset import functions.  
![Screenshot from 2025-02-01 19-08-40](https://github.com/user-attachments/assets/e2e51f16-19a5-48f4-b9e6-2c7293a600df)
  


