# Deployment Overview
The overall project architecture consists of two parts. The front-end folder is a node.js project that uses React, Javascript and other libraries. The backend folder is a Django backend that handles the database and endpoints for data fetching. Each will be deployed on their own Heroku Dynos to handle their respective client side and server side. To deploy to a new server, each folder should have the Procfile ready to run deployment instructions.

# Deploying Production Ready Code to Front End
1. On heroku, create a new application on the site
2. If in root, CD into frontend
3. git init to initialize the frontend folder as it's own repo for heroku.
4. In the command line, call heroku git:remote -a <application name> to have a reference to heroku's git repository
5. NPM install locally to prepare package.json for heroku. 
6. Add the necessary files to deploy and commit the added files
7. Run git push heroku master 
8. Verify the push was successful

# Deploying Production Ready Code to Back End
1. Create a new application on Heroku
2. CD into backend from root
3. git init to initialize the backend folder as it's own repo for heroku.
4. In command line, run heroku git:remote -a <application name> to have a reference to heroku's git repository.
5. git add the appropriate files to deploy, then commit
6. git push heroku master to push the code
7. After the push is complete, run heroku run -a app python manage.py migrate
8. run heroku run -a app python manage.py createsuperuser