### These are end points local to our server, public ones are [here](https://github.com/forgeno/CMPUT404-group-project/blob/master/example-article.json)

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

request: POST

response: 200 OK

```
{"Create Post Success"}
```

response: 400

```
{"SOME_FIELD":["SOME_ERROR_MESSAGE"]}
```





