1. Login to back end admin page
2. Create a `User` with the username, password you expect the other group to use

![GitFriends creating user for foreign server](https://raw.githubusercontent.com/forgeno/CMPUT404-group-project/master/screenshots/creating_user_for_foreign_server.png)

3. Create a `Server User` with:
* User: the `User` you just created
* Host: the host of the other group (make sure it ends with a /)
* Prefix: prefix for their endpoint eg: http://127.0.0.1:8000/api/post, put "api/" as the prefix, "http://127.0.0.1:8000/" as the host (make sure it ends with a /)
* Send username: the username the other group gives you
* Send password: the password the other group gives you
* Required trailing slash: check if the group's endpoint ends with /

![GitFriends connecting to foreign server](https://raw.githubusercontent.com/forgeno/CMPUT404-group-project/master/screenshots/connecting_to_foreign_server.png)