# CMPUT404-group-project

###How to run:

from root:

First time setup:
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

```
cd backend
./manage.py runserver
cd frontend
npm run start
``` 
to run front and backend server 

go to http://127.0.0.1:8000/ for the front end



