public endpoints documentations are [here](https://github.com/forgeno/CMPUT404-group-project/blob/master/example-article.json)

currently implemented:

* GET `/api/posts` (all posts marked as public on the server)

* GET `/api/author/<authorid>/friends/` (list of friends' author id of <authorid>)

* GET `/api/author/<authorid>` (author profile of <authorid>)

* POST `/api/friendrequest` (send a friend frequest)

### These are end points local to our server

* `/api/auth/register/`

request: POST

input:

```
{
        "username": "test_username",
        "password": "test_pw",
        "displayName": "test_displayname",
        "github": "https://github.com/forgeno/", #optional
        "bio": "some bio", #optional
        "firstName": "first-name", #optional
        "lastName": "last-name", #optional
        "email": "aa@gmail.com" #optional
}
```

response: 200 OK

```
{"Register success"}
```

response: 400

```
{"Register failed"}
```

***

* `/api/auth/login/`


request: POST

input:

```
{
        "username": "test_username",
        "password": "test_pw"
}
```

response: 200 OK

```
{"http://127.0.0.1:5454/8d919f29c12e8f97bcbbd34cc908f19ab9496989"}
```

response: 400

```
{"SOME_ERROR_MESSAGE"}
```

***

* `/api/categories/`

request: GET

response: 200 OK

```
[
    {"name": "test_category_1"}, 
    {"name": "test_category_2"}
]
```

***


* `/api/posts/`

（comments, paging is not implemented yet）

request: POST

input:

```
{"title": "A post title about a post about web dev",
                   "source": "http://lastplaceigotthisfrom.com/posts/yyyyy",
                   "origin": "http://whereitcamefrom.com/posts/zzzzz",
                   "description": "This post discusses stuff -- brief",
                   "contentType": "text/plain",
                   "content": "public_post content",
                   "author": {
                       "id": "http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                       "host": "http://127.0.0.1:5454/",
                       "displayName": "Lara Croft",
                       "url": "http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                       "github": "http://github.com/laracroft"
                   },
                   "categories": ["test_category_1", "test_category_2"],
                   "published": "2015-03-09T13:07:04+00:00",
                   "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
                   "visibility": "PUBLIC",
                   "visibleTo": [],
                   "unlisted": False
}
```

response: 200 OK

```
{"Create Post Success"}
```

response: 400

```
{"SOME_FIELD":["SOME_ERROR_MESSAGE"]}
```

* `/api/posts/<POST_ID>`

request: PUT

input:

```
same as post request
```

response: 200 OK

```
{"Success: Successfully updated the post"}
```

response: 400

```
{"SOME_ERROR_MESSAGE"}
```


* `/api/posts/<POST_ID>`

request: DELETE

response: 200 OK

```
{"Delete Post Success"}
```

response: 400

```
{"SOME_ERROR_MESSAGE"}
```

***

* `/api/unfriend/`

request: POST

input:

```
{
        "query": "unfriend",
        "author": {
            "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
            "host": "http://127.0.0.1:5454/",
            "displayName": "Greg Johnson",
            "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
        },
        "friend": {
            "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281",
            "host": "http://127.0.0.1:5454/",
            "displayName": "Lara Croft",
            "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
        }
    }
```

response: 200 OK

```
{"Unfriend Request Success"}
```

response: 400

```
{"Unfriend Request Fail"}
```

* `/api/followers/<authorid>`

request: GET

response: 200 OK

```
{
            "query": "followers",
            "authors": [
                "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281"
            ]
}
```

response: 400

```
{"SOME_ERROR_MESSAGE"}
```
/api/author/<authorid>

Response: 200 OK
```
{
            'id': 'http://127.0.0.1:5454/author/{}'.format(self.authorProfile.id), 
            'host': self.authorProfile.host, 
            'displayName': self.authorProfile.displayName, 
            'url': 'http://127.0.0.1:5454/author/{}'.format(self.authorProfile.id),
            'github': self.authorProfile.github, 
            'firstName': self.authorProfile.firstName, 
            'lastName': self.authorProfile.lastName, 
            'email': self.authorProfile.email, 
            'bio': self.authorProfile.bio, 
            'friends': [
            {
                'id': 'http://127.0.0.1:5454/author/{}'.format(self.authorProfile2.id), 
                'host': self.authorProfile2.host, 
                'displayName': self.authorProfile2.displayName, 
                'url': 'http://127.0.0.1:5454/author/{}'.format(self.authorProfile2.id),
                'github': self.authorProfile2.github, 
                'firstName': self.authorProfile2.firstName, 
                'lastName': self.authorProfile2.lastName, 
                'email': self.authorProfile2.email, 
                'bio': self.authorProfile2.bio, 
                }, 
            {
                'id': 'http://127.0.0.1:5454/author/{}'.format(self.authorProfile4.id), 
                'host': self.authorProfile4.host, 
                'displayName': self.authorProfile4.displayName, 
                'url': 'http://127.0.0.1:5454/author/{}'.format(self.authorProfile4.id), 
                'github': self.authorProfile4.github, 
                'firstName': self.authorProfile4.firstName, 
                'lastName': self.authorProfile4.lastName, 
                'email': self.authorProfile4.email, 
                'bio': self.authorProfile4.bio, 
            }]
        }
```



