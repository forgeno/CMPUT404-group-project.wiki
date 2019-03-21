# CMPUT404-group-project

### How to run (DEV):

First time setup: (from root)

```
virtualenv venv --python=python3
source venv/bin/activate
pip install -r requirements.txt
cd frontend
npm install
cd ../backend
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
frontend server: http://127.0.0.1:3000/

backend server: http://127.0.0.1:8000/

