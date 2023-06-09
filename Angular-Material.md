## Installation of Angular Material. use below commnd.
ng add @angular/material

After installation of Angular Material It will add following changes in your applciation

Change 1: In package.json it will below entries.

"@angular/animations": "~13.3.0",
"@angular/cdk": "^13.3.9",
"@angular/material": "^13.3.9",


Change 2: It will add below entreis in index.html file

  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">


change 3: In angular.json file it will add under script of Applciation.

"styles": [
              "./node_modules/@angular/material/prebuilt-themes/indigo-pink.css",
            ],

change4 : in styles.css it will add below code.

html, body { height: 100%; }
body { margin: 0; font-family: Roboto, "Helvetica Neue", sans-serif; }