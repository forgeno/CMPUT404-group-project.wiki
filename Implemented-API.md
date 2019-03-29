Backend currently hosted on: `https://radiant-savannah-77591.herokuapp.com/`

Note:

* All endpoints require HTTP Basic Auth except `/api/auth/login/` and `/api/auth/register/` 

Example `<postid>` 

* for local post: `dbd86423-91e2-4f25-85b1-30436178504c`

* eg: `https://radiant-savannah-77591.herokuapp.com/api/posts/dbd86423-91e2-4f25-85b1-30436178504c`

* for foreign post: `https%3A%2F%2Fsleepy-inlet-91763.herokuapp.com%2Fapi%2Fposts%2F52a2d33d-623e-4da1-864d-c7eb116d53fb`

* eg: `https://radiant-savannah-77591.herokuapp.com/api/posts/https%3A%2F%2Fsleepy-inlet-91763.herokuapp.com%2Fapi%2Fposts%2F52a2d33d-623e-4da1-864d-c7eb116d53fb`

Example `<authorid>` 

* for local author: `54af9670-2868-4c21-a909-ff53417f2385`

* eg: `https://radiant-savannah-77591.herokuapp.com/api/author/54af9670-2868-4c21-a909-ff53417f2385`

* for foreign author: `https%3A%2F%2Fsleepy-inlet-91763.herokuapp.com%2Fauthor%2F8e54d03e-3751-496f-b708-f49c693cdb89`

* eg: `https://radiant-savannah-77591.herokuapp.com/api/author/https%3A%2F%2Fsleepy-inlet-91763.herokuapp.com%2Fauthor%2F8e54d03e-3751-496f-b708-f49c693cdb89`

The header below is included in foreign requests to our server to identify what foreign user is requesting for information from us. Our front end server does not require this header.

 `X-Request-User-ID: https://<host_name>/author/<id>`

## Currently implemented:

### Endpoints following [example-article.json](https://github.com/forgeno/CMPUT404-group-project/blob/master/example-article.json)

Pagination is not supported when getting posts

1. GET `/api/posts` (all posts marked as public on the server)

2. GET `/posts/<postid>` (access to a single post with id = `<postid>`, ending with a / will not work)

3. GET `/author/posts` (posts that are made by authors the currently authenticated author is following and have read access)

4. GET `/api/author/<authorid>/friends/` (list of friends of `<authorid>`)

5. GET `/api/author/<authorid>` (author profile of `<authorid>`, ending with a / will not work)

6. GET `/api/author/<authorid>/posts/` (all posts made by `<authorid>` visible to the currently authenticated user)

7. POST `/api/friendrequest` (send a friend request, if the "friend" is on a foreign server, the request will be forwarded to the other server to update their server too. [/api/unfollow/](#unfollow_endpoint) has the same idea when unfollowing)

8. POST `/api/unfollow` (Sends an unfollow request to a user.)

9. POST `/api/posts/<postid>/comments`

sample input: 

note: the `post` argument will be the source of truth of which post this comment is for

```
{
	"query": "addComment",
	"post":"http://whereitcamefrom.com/posts/zzzzz",
	"comment":{
	    "author":{
                   "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
		   "host":"http://127.0.0.1:5454/",
		   "displayName":"Greg Johnson",
                   "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
		   "github": "http://github.com/gjohnson"
	   },
	   "comment":"Sick Olde English",
	   "contentType":"text/markdown"
	}
}
```

***

### End points Specific to Our Server

1. POST `/api/auth/register/` (Registers a user with our server)

2. POST `/api/auth/login/` (Attempts to login with given payload)

3. POST `/api/categories/` (Returns all unique categories from our server)

4. POST `/api/posts/` (Creates a new post)

5. PUT/DELETE `/api/posts/<postid>` (Updates or deletes an existing post)

6. POST `/api/unfollow/` (Unfollows user A from user B)

7. GET `/api/followers/<authorid>` (Returns list of follows pertaining to authorid)

8. POST `/api/author/<authorid>` (Updates an existing profile's information)

***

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

Endpoint for creating a post（comments is not implemented yet）

* `/api/posts/`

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

Endpoint for updating a post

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

Endpoint for deleting a post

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

Endpoint for "author" to unfriend "friend", "friend" would still be following "author"

* <a name="unfollow_endpoint">`/api/unfollow/` </a>

note: this api supports cross server unfollowing by forwarding the request to the foreign author's server to update the other server instead of updating locally to avoid inconsistency across servers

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

Endpoint to get list of authors `<authorid>` is being followed by (friend request to `<authorId>`)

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

Endpoint for updating author profile of `<authorid>`

* `/api/author/<authorid>`

request: POST

input:

```
{
            "displayName": "updating display name",
            "github": "http://www.github.com/updated_in_test",
            "bio": "updating bio",
            "firstName": "updating first name",
            "lastName": "updating last name",
            "email": "TDD4lyfe@unittest.com"
}
```

Response: 200 OK

```
{"Success: Successfully updated profile"}
```

Response: 400 

```
{SOME_ERROR_MESSAGE}
```




