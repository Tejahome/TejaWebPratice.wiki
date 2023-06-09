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
![image](https://github.com/Tejahome/TejaWebPratice/assets/37201530/7b9840ed-bb9a-4bc8-ae88-cde92baf3cd4)





