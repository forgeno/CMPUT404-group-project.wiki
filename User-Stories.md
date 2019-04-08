# User Stories
TODO means we need either screenshots or text explanations added. 

##  As an author I want to make posts.
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/creating_post_page1.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/create_post_categories.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/create_post_visibility_settings.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/creating_post_page2.png]]   

##   As an author, posts I create can link to images.
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/creating_post_img.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/creating_post_img2.png]]

##   As a server admin, images can be hosted on my server.
Authors can make a post with an image, and it would be stored in our DB and retrieved from a GET request.

##   As an author, posts I create be private to me
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/privateToMe.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/private2.png]]

##   As an author, posts I create be private to another author
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/private1.png]]

##   As an author, posts I create be private to my friends
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/friends.png]]

##   As an author, posts I create be private to friends of friends
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/foaf.png]]

##   As an author, posts I create be private to only friends on my host
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/serveronly.png]]

##   As an author, posts I create can be public
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/public.png]]

##   As an author, posts I make can be in simple plain text
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/creating_post_page2.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/creating_post_plaintext.png]]

##   As an author, posts I make can be in markdown (commonMark is good)
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/creating_post_markdown.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/creating_post_markdown2.png]]

##   As an author, I want a consistent identity per server
Every author has a unique username and assigned id after registering

##   As a server admin, I want to host multiple authors on my server
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/multiple_authors_hosted_locally.png]]
##   As a server admin, I want to share or not share posts with users on other servers.
When a foreign node is added, our local posts will appear on their feeds. When the foreign node is removed, the posts will stop appearing.
##   As a server admin, I want to share or not share images with users on other servers.
When a foreign node is added, our local posts with images will appear on their feeds. When the foreign node is removed, the posts with images will stop appearing.

##   As an author, I want to pull in my github activity to my "stream"
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/githubActivity.png]]

##   As an author, I want to post posts to my "stream"
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/stream.png]]

##   As an author, I want to delete my own posts.
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/deletePost.png]]

##   As an author, I want to befriend local authors
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/friendRequestsWithLocalAndForeign.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/friendsWithLocalAndForeign.png]]

##   As an author, I want to befriend remote authors
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/diffHostFriendRequest.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/befriendedRemote.png]]

##   As an author, I want to feel safe about sharing images and posts with my friends -- images should not publicly accessible without authentication.
All endpoints for accessing images and posts are protected by basic auth.

##   As an author, I want un-befriend local and remote authors
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/friendsWithLocalAndForeign.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/unbefriendLocal.png]]

##   As an author, I want to be able to use my web-browser to manage my profile
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/author_page.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/editAuthor.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/editAuthor2.png]]

##   As an author, I want to be able to use my web-browser to manage/author my posts
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/editPost.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/modify_author.png]]

##   As a server admin, I want to be able add, modify, and remove authors.
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/add_author_screen.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/modify_author.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/delete_author.png]]

##   As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server
To finalize user setup, the server admin must check the isValid label in the author profiles
https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/approve_author.png
##   As a server admin, I don't want to do heavy setup to get the posts of my author's friends.

There is no setup, everything is done in the api after adding a node

##   As a server admin, I want a restful interface for most operations
All operations on endpoints use AJAX and can only be accessed using methods of GET, PUT, POST and DELETE.
##   As an author, other authors cannot modify my data
If the currently logged in author attempts to modify another author's data, a 403 status will be returned

##   As an author, I want to comment on posts that I can access
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/comments1.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/comments2.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/comments3.png]]

##   As an author, my server will know about my friends
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/friendsWithLocalAndForeign.png]]

##   As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/local_author.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/follow_local_author.png]]

##   As an author, I want to know if I have friend requests.
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/friendRequestsWithLocalAndForeign.png]]

##   As an author I should be able to browse the public posts of everyone
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/publicPosts.png]]

##   As an author I should be able to browse the posts of others depending on my status
If you are logged in, you can browse posts in Stream page and public page

##   As a server admin, I want to be able to add nodes to share with
[click for details](https://github.com/forgeno/CMPUT404-group-project/wiki/How-to-establish-connections-to-other-servers)

##   As a server admin, I want to be able to remove nodes and stop sharing with them.
As an admin, you can go into the users model and manually delete related user object, the server user object linked will be deleted automatically.

##   As a server admin, I can limit nodes connecting to me via authentication.

All endpoints except login and register is protected by HTTP Basic Auth

##   As a server admin, node to node connections can be authenticated with HTTP Basic Auth

All endpoints except login and register is protected by HTTP Basic Auth

##   As a server admin, I can disable the node to node interfaces for connections that are not authenticated!

All endpoints except login and register is protected by HTTP Basic Auth

##   As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images)
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/unlisted1.png]]
[[https://github.com/forgeno/CMPUT404-group-project/blob/master/screenshots/unlisted2.png]]

