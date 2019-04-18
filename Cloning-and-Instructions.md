# Instructions for cloning 

## Extracted from text file on laptop

node .\server.js = main command, be sure to re-run this if you cancel out of it in terminal (same applies to NG serve)

---------URL------------

localhost:4200 = full page (client)

localhost:8081/api/posts = json data/server data

<!-- Running the Project -->

first open cmd

git clone into folder on C drive folder

type in project path and run with code .

open terminal in code,  install npm's then cd into Backend folder

if doesnt work, then go to cmd and type in path on top of note here and wait for ng serve to operate

after, type localhost:4200 (or node .\server.js if it didn't work)

page should load

----------------------------------------------------------------------

<------ do these commands in parent folder ------>

npm install -g @angular/cli 

npm install --save @angular/material @angular/cdk @angular/animations

npm install express --save 
//in code . if express is not found

npm install mongoose

node .\server.js -> in Backend folder

C:\Users\G00347106\AppData\Roaming\npm\ng serve (- run in cmd after full path of project)

<---- GitHub ---->

git remote add origin https://github.com/moecherry99/MongoPro.git

git push -u origin master

git remote rm origin

<---- mLab/Mongoose ---->

Mongoose = put this in URL

https://api.mlab.com/api/1/databases/lab7/collections?apiKey=Vc-0mIrzV6TxVjYtBB9LpWTIRNkpcLLg
Vc-0mIrzV6TxVjYtBB9LpWTIRNkpcLLg

--------------------

When loading for first time after closing down on home laptop, open it on code and go to Backend folder (after View -> Terminal)
and type node./server js
Simultaneously (preferably before), go into MainProject folder and type ng serve then go to localhost:4200

CTRL+C will get you out of these running commands if you click on terminal/cmd

<------Fire Base --------->

https://firebase.google.com/docs/web/setup?authuser=0
npm install -g firebase-tools

firebase serve

localhost:5000