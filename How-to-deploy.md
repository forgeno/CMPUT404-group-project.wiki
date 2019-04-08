# Deployment Overview
The overall project architecture consists of two parts. The front-end folder is a node.js project that uses React, Javascript and other libraries. The backend folder is a Django backend that handles the database and endpoints for data fetching. Each will be deployed on their own Heroku Dynos to handle their respective client side and server side. To deploy to a new server, each folder should have the Procfile ready to run deployment instructions.

# Deploying Production Ready Code to Front End

1. On heroku, create a new application on the site
2. ```cd frontend``` (if in root)
3. Run ```git init``` to initialize the frontend folder as it's own repo for heroku.
4. In the command line, run ```heroku git:remote -a <application name>``` to have a reference to heroku's git repository
5. ```npm install``` locally to prepare package.json for heroku. 
6. ```git status``` to check files to be added. 
7. ```git add <files>``` to add files to heroku
8. ```git commit -m "a meaningful message"```
9. ```git push heroku master``` to deploy
10. Verify the push was successful

# Deploying Production Ready Code to Back End
1. Create a new application on Heroku
2. ```cd backend``` (if in root)
3. Run ```git init``` to initialize the frontend folder as it's own repo for heroku.
4. In the command line, run ```heroku git:remote -a <application name>``` to have a reference to heroku's git repository
5. ```git add``` the appropriate files to deploy
6. In ```settings.py```, modify ```ALLOWED_HOSTS``` to be the host name and change ```BACKEND_URL = the full host name```
7. ```git commit -m "meaningful message``` to make changes to the repo locally
8. ```git push heroku master``` to push the code
9. After the push is complete, run ```heroku run -a app python manage.py migrate```
9. run ```heroku run -a app python manage.py createsuperuser```