# CMPUT404-group-project

### How to set up for dev:

First time setup: (from root)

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

go to http://127.0.0.1:8000/ for the front end (not the one with port 3000)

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


