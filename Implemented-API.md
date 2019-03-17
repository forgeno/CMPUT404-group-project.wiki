
Note:

All endpoints require HTTP Basic Auth except `/api/auth/login/` and `/api/auth/register/` 

`<postid>` is a uuid4 id

`<authorid>` is a uuid4 id

## Currently implemented:

### end points from [example-article.json](https://github.com/forgeno/CMPUT404-group-project/blob/master/example-article.json)

* GET `/api/posts` (all posts marked as public on the server)

* GET `/posts/<postid>` (access to a single post with id = `<postid>`)

* GET `/author/posts` (posts that are visible to the currently authenticated user)

* GET `/api/author/<authorid>/friends/` (list of friends' author id of `<authorid>`)

* GET `/api/author/<authorid>` (author profile of `<authorid>`)

* GET `/api/author/<authorid>/posts/` (all posts made by `<authorid>` visible to the currently authenticated user)

* POST `/api/friendrequest` (send a friend request)

### end points local to our server

End point to send a post request to register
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
Endpoint for sending a POST request to login to the application.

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
{
   authorId: "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
   displayName: "SOME_DISPLAY_NAME"
}
```

response: 400

```
{"SOME_ERROR_MESSAGE"}
```

***
Endpoint for getting categories
Returns categories 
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
<b>
Endpoint for retrieving a list of posts. The POST request sends a request to add a new post object into the DB
（comments, paging is not implemented yet）

request: POST

input:

```
{
    "title": "A post title about a post about web dev",
    "description": "This post discusses stuff -- brief",
    "contentType": "text/plain",
    "content": "public_post content",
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

* `/api/posts/<postid>`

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


* `/api/posts/<postid>`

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

* `/api/unfollow/`

request: POST

input:

```
{
        "query": "unfollow",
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

***

* `/api/followers/<authorid>`

request: GET

response: 200 OK

each object inside authors is a object of the author's profile without friends
```
{
            "query": "followers",
            "authors": [
                {
                    "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                    "host": "http://127.0.0.1:5454/",
                    "displayName": "Greg Johnson",
                    "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                }，
                {
                    "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281",
                    "host": "http://127.0.0.1:5454/",
                    "displayName": "Greg Johnson 2",
                    "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281",
                }
            ]
}
```

response: 400

```
{"SOME_ERROR_MESSAGE"}
```
* /api/author/<authorid>

request: GET

Response: 200 OK
```
{
            'id': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54601', 
            'host': 'http://127.0.0.1:5454/', 
            'displayName': 'Lara Croft', 
            'url': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54601',
            'github': 'http://github.com/lara_Croft', 
            'firstName': 'Lara', 
            'lastName': 'Croft', 
            'email': 'croft@cfort.com', 
            'bio': 'TDD FOR LYFE', 
            'friends': [
            {
                'id': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54603', 
                'host': 'http://127.0.0.1:5454/', 
                'displayName': 'LaraCroft2', 
                'url': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54603'),
                'github': 'http:github.com/laracroft2', 
                'firstName': 'Lara', 
                'lastName': 'Croft2', 
                'email': 'croft4life@l.com', 
                'bio': 'I h8 TDD', 
                }, 
            {
                'id': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54605', 
                'host': 'http://127.0.0.1:5454/', 
                'displayName': 'Display Me', 
                'url': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54605', 
                'github': 'http://github.com/displayme', 
                'firstName': 'display', 
                'lastName': 'me', 
                'email': 'displayme@displayme.com', 
                'bio': 'disaply me', 
            }]
        }
```

* /api/author/<authorid>/posts/


Endpoint for retrieving a list of posts for a specific author. The arguments it takes is an authorid and it returns
a list of post objects that were made by that specific author.


Response: 200 OK
```
example /api/author/de305d54-75b4-431b-adb2-eb6b9e54601/posts/

{
            'id': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54601', 
            'host': 'http://127.0.0.1:5454/', 
            'displayName': 'Lara Croft', 
            'url': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54601',
            'github': 'http://github.com/lara_Croft', 
            'firstName': 'Lara', 
            'lastName': 'Croft', 
            'email': 'croft@cfort.com', 
            'bio': 'TDD FOR LYFE', 
            'friends': [
            {
                'id': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54603', 
                'host': 'http://127.0.0.1:5454/', 
                'displayName': 'LaraCroft2', 
                'url': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54603'),
                'github': 'http:github.com/laracroft2', 
                'firstName': 'Lara', 
                'lastName': 'Croft2', 
                'email': 'croft4life@l.com', 
                'bio': 'I h8 TDD', 
                }, 
            {
                'id': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54605', 
                'host': 'http://127.0.0.1:5454/', 
                'displayName': 'Display Me', 
                'url': 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e54605', 
                'github': 'http://github.com/displayme', 
                'firstName': 'display', 
                'lastName': 'me', 
                'email': 'displayme@displayme.com', 
                'bio': 'disaply me', 
            }]
        }
```




