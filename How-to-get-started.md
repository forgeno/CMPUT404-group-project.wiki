# CMPUT404-group-project

### How to set up for dev:

First time setup: (from root)

update backend/project_404_T5/settings.py:

uncomment the line BACKEND_URL = "http://127.0.0.1:8000/" and 

comment out the line BACKEND_URL = "https://radiant-savannah-77591.herokuapp.com/"

also make sure it ends with a /

```
virtualenv venv --python=python3
source venv/bin/activate
cd frontend
npm install
cd ../backend
pip install -r requirements.txt
./manage.py migrate
``` 
to install requirements, front end packages 

<br />

```
cd backend
./manage.py runserver
```

```
cd frontend 
npm run start
``` 
to run front and backend server on seperate terminals if you dont want to run it forever

go to http://localhost:3000/ for the frontend (not 127.0.0.1:3000)

go to http://127.0.0.1:8000/admin/ for the backend admin site

shortcut to create a user (not a superuser)

```
curl --request POST \
--url http://localhost:8000/api/auth/register/ \
--header 'content-type: application/json' \
--data '{
  "username": "test5",
  "password": "test5",
  "displayName": "test5",
  "github": "test5",
  "bio": "bio",
  "firstName": "first-name",
  "lastName": "last-name",
  "email": "email",
  "isValid": true
}'
```


