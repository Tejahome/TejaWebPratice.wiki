### Create Work Space in Angular. Use Below Command.
Ng new RepoName --createApplication=false.
ex: Ng new TejaWeb --createApplication=false.

### Create a Application in Angular workspace.

Ex: Ng generate app Teja-UI 

by default Angular will create an application in Projects folder.If you don't want Projects folder and Generate an Application in same root directory.Follow below step.
1)Open Angular.json file in root directory and make "newProjectRoot": "". so it will generate a application in root level.

If you want to generate an application or libraray in custom folder. Then make "newProjectRoot": "Foldername". so it will generate an app in folder level.

![image](https://github.com/Tejahome/TejaWebPratice/assets/37201530/13098502-a5db-4d28-bbdd-100c74b274b4).

After Created an applciation in workspace an Angular will create an entry in Angular.json file. New application will added under "Proejcts" section with the applciation name.
![image](https://github.com/Tejahome/TejaWebPratice/assets/37201530/7b9840ed-bb9a-4bc8-ae88-cde92baf3cd4).



### How to create a library.
To create a library in angular workspace. make sure that "newProejctRoot" entry in Anular.json file.If you mention any folder. It will create library in that folder itself.
"newProjectRoot": "libraries". so now angular will create a library in "libraries" folder.

Ng generate library Teja-controls.

So it creates a new library in Libraries folder with Teja-controls name. Once new library is created, then the entry will be added under Projects section of angular.json file.

![image](https://github.com/Tejahome/TejaWebPratice/assets/37201530/1a3f0fa0-b4a2-41f5-a50d-37860b2e22a1)






