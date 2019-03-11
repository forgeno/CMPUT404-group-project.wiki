public endpoints documentations are [here](https://github.com/forgeno/CMPUT404-group-project/blob/master/example-article.json)

currently implemented:

* GET `http://service/posts` (all posts marked as public on the server)

* GET `http://service/author/<authorid>/friends/`

* GET `http://service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e`

### These are end points local to our server

* /api/categories/

request: GET

response: 200 OK

```
[
    {"name": "test_category_1"}, 
    {"name": "test_category_2"}
]
```

* /api/posts/

（comments, paging is not implemented yet）
request: POST

response: 200 OK

```
{"Create Post Success"}
```

response: 400

```
{"SOME_FIELD":["SOME_ERROR_MESSAGE"]}
```
* /api/unfriend/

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




