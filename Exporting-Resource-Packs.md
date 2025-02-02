You will need the [Humanizer Import](Humanizer-Import) plugin installed.  

Once you've imported your equipment, materials, animations or targets, you will want to pack them. Open the dialogue from Project > Tools > Humanizer Import > Generate ZIP  
![Screenshot from 2025-02-01 21-52-15](https://github.com/user-attachments/assets/77e62cde-80b9-4c6a-8c13-a425af91ea55)  

You'll want to specify a new pack name, and select all the assets you want to include in the ZIP. you can also select an existing pack to modify and regenerate.  
![Screenshot from 2025-02-01 21-56-44](https://github.com/user-attachments/assets/7808d4c4-dec7-49dc-bea9-5c1369f66bea)
![Screenshot from 2025-02-01 21-57-06](https://github.com/user-attachments/assets/6a85017c-c074-498e-863b-f9fd9b0925d4)

When you hit 'Generate' it will save the pack config and create a new zip file in the res://export folder (godot does not recognize zips so you'll have to open the file browser to see it)  
![Screenshot from 2025-02-01 22-00-10](https://github.com/user-attachments/assets/76aaea0c-759a-4033-a09f-20264c435e1b)  

You can then move the zips into any folder defined in the Project Settings > Asset Import Paths, it has "res://humanizer" and "user://humanizer" by default, but you can add more paths if needed.  
![Screenshot from 2025-02-01 22-20-22](https://github.com/user-attachments/assets/7fa823dd-4a53-4c59-8b80-a35f653fc0a5)


