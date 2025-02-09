In version 2, you can find the animation import node in the [Authoring Scene](Authoring-Scene). Click on the node, and a dialouge with some options should show up in the inspector on the right. Hit the run checkbox to generate the resource. You can find the mixamo character in data/animations/mixamo_character/mixamo_reduced.fbx  
 
In version 3 you will need the [Import Plugin](Import-Plugin) installed, and the mixmo_reduced will be at addons/humanizer_import/animation/mixamo_reduced.fbx. This is the reduced mesh that you will upload to www.Mixamo.com    
![Screenshot from 2025-02-01 20-10-50](https://github.com/user-attachments/assets/4cb08675-2311-4ed2-b883-28cd4c957cdb)
  
Hit 'Next' and select whatever animation you want  
![Screenshot from 2025-02-01 20-13-11](https://github.com/user-attachments/assets/11a5cb0c-14b1-4781-8030-e6d4c96c45df)
  
Use the Download button, make sure 'FBX binary(.fbx)' and 'with skin' are enabled. The other options are up to you, then push 'Download'  
![Screenshot from 2025-02-01 20-20-04](https://github.com/user-attachments/assets/a4ecf5c6-1e93-44a5-a96a-21817f4be6f6)  
  
Now you'll want to make a new folder in the res://data/input/animation. I've called it 'rpg' for this example, The foldername will determine what library name the animations are saved to. The filenames will become the animation name. You can add -loop to the filename to make the animation loop    
![Screenshot from 2025-02-01 21-11-05](https://github.com/user-attachments/assets/7209cddf-5ee0-4b02-9b53-54cbb45e473d)  

Then from the toolbar, select tools > humanizer import> animations  
![Screenshot from 2025-02-01 21-17-54](https://github.com/user-attachments/assets/9425154f-2d1e-4be8-8c2d-19e0f9f37e53)  
  
Select the folder, you can see that the library name and input folder change. You can toggle the root bone motion as well, which will transfer all the hip movement to the root bone instead.  

![Screenshot from 2025-02-01 21-21-18](https://github.com/user-attachments/assets/7382cbb7-ea9f-4318-99eb-640bc84a37da)
![Screenshot from 2025-02-01 21-21-52](https://github.com/user-attachments/assets/e7dbe9b0-e8be-42ab-a7ef-cf29027de3f1)  

When you hit run it will throw errors, this is expected. You can find the animation library resource in the res://data/generated/animation. If there is already a file there with that name it will be incremented.      
![Screenshot from 2025-02-01 21-22-15](https://github.com/user-attachments/assets/be794dc5-cdee-4f82-8b72-c9f566c9aef8)  
![Screenshot from 2025-02-01 21-22-48](https://github.com/user-attachments/assets/aac0a822-1095-4bac-b5d5-179e1d8d89e8)
  
You can now use the AnimationLibrary Resource and manually add it to an AnimationTree, or [Export it in a ZIP File](Exporting-Resource-Packs) to be loaded at run-time 
