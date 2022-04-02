# API Documentation

This is the documentation for our API. Our service host is `https://tik-tak-toe-cmput404.herokuapp.com/`.

NOTE: Request formats documented as json require json. Other cases are explicitly specified (http form).
## Endpoints Overview

This table is a general overview of all the API endpoints. For specific information such as response visit that endpoint's detailed explanation below (detail links in table). Scroll the table to the right to view the detail links if they're not visible on your browser.

| URI | Methods| auth required | Description | Details Links |
| ----------- |----------- | ----------- | ----------- | ----------- |
| `/authors`    |GET  | |Get all authors  |[GET](#get-all-authors)|
| `/authors/<int:author_id>`|GET | |Get a single author|[GET](#get-single-author)|
| `/authors/<int:author_id>/posts/<int:post_id>`|GET| |Get a single post|[GET](#get-single-post)|
| `/authors/<int:author_id>/posts`|GET| | Get an authors posts|[GET](#get-authors-posts)|
| `/authors/<int:author_id>/posts`|POST | ✔ | Make a post|[POST](#make-post)|
| `/authors/<int:author_id>/posts/<int:post_id>`|POST, PUT, DELETE | ✔| Modify, create or delete a post|[POST](#modify-posts), [PUT](#create-post), [DELETE](#remove-post)|
| `/authors/<int:author_id>/posts/<int:post_id>/comments`|GET| | Get a post's comments|[GET](#get-post-comments)|
| `/authors/<int:author_id>/posts/<int:post_id>/comments`|POST|✔ | Create a comment on a post|[POST](#create-comment)|
| `/authors/<int:author_id>/posts/<int:post_id>/image`|GET| |Get an image post|[GET](#get-image-post)|
| `/authors/<int:author_id>/followers`|GET| | Get an authors followers|[GET](#get-all-authors-followers)|
| `/authors/<int:author_id>/followers/<int:follower_id>`|GET| | Check if an author is a follower|[GET](#check-is-following)|
| `/authors/<int:author_id>/followers/<int:follower_id>`|DELETE|✔ | Stop following an author|[DELETE](#stop-following)|
| `/authors/<int:author_id>/followers/<int:follower_id>`|PUT|✔ | Start following an author|[PUT](#follow)|
| `/authors/<int:author_id>/inbox`|GET, POST, DELETE|✔ | Get, Update or Delete Author inbox|[GET](#get-inbox), [POST](#post-inbox), [DELETE](#remove-inbox)
| `/authors/<int:author_id>/posts/<int:post_id>/likes`|GET| | Get a Post's likes|[GET](#get-post-like)
| `/authors/<int:author_id>/posts/<int:post_id>/likes`|PUT, DELETE| | Add or remove a Post's like|[PUT](#create-post-like), [DELETE](#remove-post-like)
| `/authors/<int:author_id>/posts/<int:post_id>/comments/<int:comment_id>/likes`|GET| | Get a comment's likes|[GET](#get-comment-likes)
| `/authors/<int:author_id>/posts/<int:post_id>/comments/<int:comment_id>/likes`|PUT, DELETE| | Add or remove a comment's like|[PUT](#add-comment-like), [DELETE](#remove-comment-like)
| `/authors/<int:author_id>/liked`|GET| | Get an authors likes|[GET](#get-author-liked)
| `/signup`|POST| | Sign up using github auth token|[POST](#signup)|
| `/login`|POST| | Sign in using github auth token|[POST](#login)|
| `/logout`|any|✔ | Sign out current user|[any](#logout)|
| `/user_me`|GET|✔ | Verify is user is logged in|[GET](#verify-login)|

## Endpoint Details

### Get all authors
- Description: Get all authors
- URI: `/authors`
- Method: GET
- Auth required: No

Response:
- On valid: `200 OK`


---
### Get single author
- Description: Get single author
- URI: `/authors/<int:author_id>`
- Method: GET
- Auth required: No

Response:
- On valid: 
```json
{
    "type": "author",
    #ID (int) representing the author
    "id": "5",
    #home host of author
    "host": "http://127.0.0.1:5000/",
    #author display name
    "displayName": "NameMcNameyFace",
    #URL to authors profile
    "url": "http://127.0.0.1:5000/authors/5"
    #GITHUB link to author profile
    "github": "https://github.com/NameMcNameyFace"
    #Profile picture (defaults to github profile image)
    "profileImage": "https://avatars.githubusercontent.com/u/23874239874928374982374928347?v=4"
}
```

---
### Get single Post
- Description: Get Single Post
- URI: `/authors/<int:author_id>/posts/<int:post_id>`
- Method: GET
- Auth required: No

Response:
```json
{
  "author": {
    "displayName": "Pegmode",
    "github": "https://github.com/dellahumanita",
    "host": "http://192.168.1.76:5000/",
    "id": 5,
    "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4",
    "type": "author",
    "url": "http://192.168.1.76:5000/authors/5"
  },
  "categories": [
    "kgmqp"
  ],
  "comments": "http://192.168.1.76:5000/authors/5/posts/2/comments",
  "commentsSrc": {
    "comments": [],
    "id": "http://192.168.1.76:5000/authors/5/posts/2/comments",
    "page": 1,
    "post": "http://192.168.1.76:5000/authors/5/posts/2",
    "size": 0,
    "type": "comments"
  },
  "contentType": "text/plain",
  "count": 0,
  "description": "He were playing a game We are talking He were speaking I is speaking",
  "id": 2,
  "origin": "http://192.168.1.76:5000/authors/5/posts/2",
  "published": "2022-03-02T10:31:41.149899",
  "source": "http://192.168.1.76:5000/authors/5/posts/2",
  "title": "I are talking",
  "type": "post",
  "unlisted": false,
  "visibility": "PUBLIC"
}
```

---
### Get Authors posts
- Description: Get the entirety of a given authors posts, supports pagination
- URI: `/authors/<int:author_id>/posts`
- Method: GET
- Auth required: No

Response:
```json
{
  "items": [
    {
      "author": {
        "displayName": "della",
        "github": "https://github.com/dellahumanita",
        "host": "http://192.168.1.76:5000/",
        "id": 2,
        "profileImage": "https://avatars.githubusercontent.com/u/50651099?v=4",
        "type": "author",
        "url": "http://192.168.1.76:5000/authors/2"
      },
      "categories": [
        "xbxlm"
      ],
      "comments": "http://192.168.1.76:5000/authors/2/posts/5/comments",
      "commentsSrc": {
        "comments": [],
        "id": "http://192.168.1.76:5000/authors/2/posts/5/comments",
        "page": 1,
        "post": "http://192.168.1.76:5000/authors/2/posts/5",
        "size": 0,
        "type": "comments"
      },
      "contentType": "text/plain",
      "count": 0,
      "description": "Jim were speaking We is talking",
      "id": 5,
      "origin": "http://192.168.1.76:5000/authors/2/posts/5",
      "published": "2022-03-02T10:31:41.150557",
      "source": "http://192.168.1.76:5000/authors/2/posts/5",
      "title": "I is watching television",
      "type": "post",
      "unlisted": true,
      "visibility": "PUBLIC"
    }
  ],
  "page": 1,
  "size": 1,
  "type": "posts"
}
```

---
### Make post
- Description: Make a post as an author. `author_id` and current logged in author must match
- URI: `/authors/<int:author_id>/posts`
- Method: POST
- Auth required: Yes

Response:
- Bad/No contentType: `400 Bad Request`
- Bad/No visibility: `400 Bad Request`
- On valid: `200 OK`

---
### Modify posts

- Description: Modify a given authors post.
- URI: `/authors/<int:author_id>/posts/<int:post_id>`
- Method: POST
- Auth required: Yes

Request format:
```json
{
    #author ID
    "author":"234",
    "title":"Awesome post",
    "category":"Cool Posts",
    "content":"This is a really cool post!",
    "unlisted":"false",
    "contentType":"text/plain", #MUST BE: text/plain, text/markdown, image/png or image/jpeg,
    "visibility": "PUBLIC"#MUST BE: PUBLIC or FRIENDS
}
```

Response:
- On valid: `200 OK`

---
### Create post
- Description: Create a post as an author
- URI: `/authors/<int:author_id>/posts/<int:post_id>`
- Method: PUT
- Auth required: Yes

Request format:
```json
{
    #author ID
    "author":"234",
    "title":"Awesome post",
    "category":"Cool Posts",
    "content":"This is a really cool post!",
    "unlisted":"false",
    "contentType":"text/plain", #MUST BE: text/plain, text/markdown, image/png or image/jpeg,
    "visibility": "PUBLIC"#MUST BE: PUBLIC or FRIENDS
}
```
Response:
- On valid: `201 Created`

---
### Remove post
- Description: Remove a post as an author
- URI: `/authors/<int:author_id>/posts/<int:post_id>`
- Method: DELETE
- Auth required: Yes

Response:
- On valid: `204 No Content`


---
### Get post comments
- Description: Get all the comments of a given post from a given author
- URI: `/authors/<int:author_id>/posts/<int:post_id>/comments`
- Method: GET
- Auth required: No

Response:
```json
{
  "comments": [
    {
      "author": {
        "displayName": "jasonexus",
        "github": "https://github.com/dellahumanita",
        "host": "http://192.168.1.76:5000/",
        "id": 1,
        "profileImage": "https://avatars.githubusercontent.com/u/20142047?v=4",
        "type": "author",
        "url": "http://192.168.1.76:5000/authors/1"
      },
      "comment": "Awesome post!",
      "contentType": "text/plain",
      "id": "http://192.168.1.76:5000/authors/1/posts/1/comments/1",
      "published": "2022-03-02T10:31:41.149899",
      "type": "comment"
    }
  ],
  "id": "http://192.168.1.76:5000/authors/1/posts/1/comments",
  "page": 1,
  "post": "http://192.168.1.76:5000/authors/1/posts/1",
  "size": 1,
  "type": "comments"
}
```

---
### Create comment
- Description: Create a comment on a given post 
- URI: `/authors/<int:author_id>/posts/<int:post_id>/comments`
- Method: POST
- Auth required: Yes

Request format:
```json
{
    "title": "great comment!",
    "content": "Woah I really love this post",
    "contentType":"text/plain", #MUST BE: text/plain, text/markdown, image/png or image/jpeg,
    }
```

Response:
- Bad/no contentType: `400 Bad Request`
- On valid: `200 OK`

---
### Get image post
- Description: Get/serve an image post
- URI: `/authors/<int:author_id>/posts/<int:post_id>/image`
- Method: GET
- Auth required: No

Response:
- Requested post not an image: `400 Bad Request`
- On valid: Raw image + `200 OK`


---
### Get all authors followers 
- Description: Get all authors that are following a given author
- URI: `/authors/<int:author_id>/followers`
- Method: GET
- Auth required: No

Response:
```json
{
  "items": [
    {
      "displayName": "jasonexus",
      "github": "https://github.com/dellahumanita",
      "host": "http://192.168.1.76:5000/",
      "id": 1,
      "profileImage": "https://avatars.githubusercontent.com/u/20142047?v=4",
      "type": "author",
      "url": "http://192.168.1.76:5000/authors/1"
    },
    {
      "displayName": "dalidia",
      "github": "https://github.com/dellahumanita",
      "host": "http://192.168.1.76:5000/",
      "id": 3,
      "profileImage": "https://avatars.githubusercontent.com/u/42719299?v=4",
      "type": "author",
      "url": "http://192.168.1.76:5000/authors/3"
    },
    {
      "displayName": "dalidia",
      "github": "https://github.com/dellahumanita",
      "host": "http://192.168.1.76:5000/",
      "id": 3,
      "profileImage": "https://avatars.githubusercontent.com/u/42719299?v=4",
      "type": "author",
      "url": "http://192.168.1.76:5000/authors/3"
    }
  ],
  "type": "followers"
}
```

---
### Check is following
- Description: Check if a given author(follower) is following another specific author
- URI: `/authors/<int:author_id>/followers/<int:follower_id>`
- Method: GET
- Auth required: No

Response:
```json
{
  "items": [
    {
      "displayName": "della",
      "github": "https://github.com/dellahumanita",
      "host": "http://192.168.1.76:5000/",
      "id": 2,
      "profileImage": "https://avatars.githubusercontent.com/u/50651099?v=4",
      "type": "author",
      "url": "http://192.168.1.76:5000/authors/2"
    }
  ],
  "type": "followers"
}
```

---
### Stop following
- Description: As an author(follower), stop following a given author
- URI: `/authors/<int:author_id>/followers/<int:follower_id>	`
- Method: DELETE
- Auth required: Yes

Response:
- Not auth: `401 Unauthorized`
- Follower not found: `404 not found`
- On valid: `204 No Content`

---
### Follow
- Description: As an author(follower), follow a given author 
- URI: `/authors/<int:author_id>/followers/<int:follower_id>`
- Method: PUT
- Auth required: Yes

Response:
- tried to follow self: `403 Forbidden`
- already following: `400 Bad Request`
- On valid: `200 OK`

---
### Get inbox
- Description: As an authenticated author, get an inobx
- URI: `/authors/<int:author_id>/inbox`
- Method: GET
- Auth required: Yes

Response(Post):
```json
{
  "author": "http://192.168.1.76:5000/authors/5",
  "items": [
    {
      "author": {
        "displayName": "Pegmode",
        "github": "https://github.com/Pegmode",
        "host": "http://192.168.1.76:5000/",
        "id": 5,
        "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4",
        "type": "author",
        "url": "http://192.168.1.76:5000/authors/5"
      },
      "categories": [
        "testCategory"
      ],
      "comments": "http://192.168.1.76:5000/authors/5/posts/2/comments",
      "commentsSrc": {
        "comments": [
          {
            "author": {
              "displayName": "jasonexus",
              "github": "https://github.com/jasonexus",
              "host": "http://192.168.1.76:5000/",
              "id": 1,
              "profileImage": "https://avatars.githubusercontent.com/u/20142047?v=4",
              "type": "author",
              "url": "http://192.168.1.76:5000/authors/1"
            },
            "comment": "Awesome post!",
            "contentType": "text/plain",
            "id": "http://192.168.1.76:5000/authors/1/posts/1/comments/1",
            "published": "2022-03-02T10:31:41.149899",
            "type": "comment"
          },
          {
            "author": {
              "displayName": "Pegmode",
              "github": "https://github.com/Pegmode",
              "host": "http://192.168.1.76:5000/",
              "id": 5,
              "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4",
              "type": "author",
              "url": "http://192.168.1.76:5000/authors/5"
            },
            "comment": "this comment was made automatically",
            "contentType": "text/plain",
            "id": "http://192.168.1.76:5000/authors/5/posts/1/comments/2",
            "published": "2022-03-04T03:07:25.442830",
            "type": "comment"
          }
        ],
        "id": "http://192.168.1.76:5000/authors/5/posts/2/comments",
        "page": 1,
        "post": "http://192.168.1.76:5000/authors/5/posts/2",
        "size": 2,
        "type": "comments"
      },
      "contentType": "text/plain",
      "count": 0,
      "description": "woahwoah",
      "id": 2,
      "origin": "http://192.168.1.76:5000/authors/5/posts/2",
      "published": "2022-03-02T10:31:41.149899",
      "source": "http://192.168.1.76:5000/authors/5/posts/2",
      "title": "cringe",
      "type": "post",
      "unlisted": false,
      "visibility": "PUBLIC"
    }
  ],
  "type": "inbox"
}

```
Response(request):
```json

{
  "author": "http://192.168.1.76:5000/authors/5", 
  "items": [
    {
      "items": [
        {
          "displayName": "della", 
          "github": "https://github.com/dellahumanita", 
          "host": "http://192.168.1.76:5000/", 
          "id": 2, 
          "isAdmin": false, 
          "isVerified": true, 
          "profileImage": "https://avatars.githubusercontent.com/u/50651099?v=4", 
          "type": "author", 
          "url": "http://192.168.1.76:5000/authors/2"
        }
      ], 
      "type": "followers"
    }
  ], 
  "type": "inbox"
}
```
Response(like):
```json
{
  "author": "http://192.168.1.76:5000/authors/5", 
  "items": [
    {
      "@context": "https://www.w3.org/ns/activitystreams", 
      "author": {
        "displayName": "della", 
        "github": "https://github.com/dellahumanita", 
        "host": "http://192.168.1.76:5000/", 
        "id": 2, 
        "isAdmin": false, 
        "isVerified": true, 
        "profileImage": "https://avatars.githubusercontent.com/u/50651099?v=4", 
        "type": "author", 
        "url": "http://192.168.1.76:5000/authors/2"
      }, 
      "object": "http://192.168.1.76:5000/authors/2/posts/2", 
      "summary": "della Liked your post", 
      "type": "Like"
    }
  ], 
  "type": "inbox"
}
```
---
### Post inbox
- Description: As an authenticated author, post an update to your inbox
- URI: `/authors/<int:author_id>/inbox`
- Method: POST
- Auth required: Yes

send a post, follow or like or comment object to the inbox

Request format:  
example:post
```json
{
  "author": {
    "displayName": "Pegmode",
    "github": "https://github.com/dellahumanita",
    "host": "http://192.168.1.76:5000/",
    "id": 5,
    "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4",
    "type": "author",
    "url": "http://192.168.1.76:5000/authors/5"
  },
  "categories": [
    "kgmqp"
  ],
  "comments": "http://192.168.1.76:5000/authors/5/posts/2/comments",
  "commentsSrc": {
    "comments": [],
    "id": "http://192.168.1.76:5000/authors/5/posts/2/comments",
    "page": 1,
    "post": "http://192.168.1.76:5000/authors/5/posts/2",
    "size": 0,
    "type": "comments"
  },
  "contentType": "text/plain",
  "count": 0,
  "description": "He were playing a game We are talking He were speaking I is speaking",
  "id": 2,
  "origin": "http://192.168.1.76:5000/authors/5/posts/2",
  "published": "2022-03-02T10:31:41.149899",
  "source": "http://192.168.1.76:5000/authors/5/posts/2",
  "title": "I are talking",
  "type": "post",
  "unlisted": false,
  "visibility": "PUBLIC"
    }
```
example:follow

```json
{
  "items": [
    {
      "displayName": "della",
      "github": "https://github.com/dellahumanita",
      "host": "http://192.168.1.76:5000/",
      "id": 2,
      "profileImage": "https://avatars.githubusercontent.com/u/50651099?v=4",
      "type": "author",
      "url": "http://192.168.1.76:5000/authors/2"
    }
  ],
  "type": "followers"
}
```

example:like
```json
    {
      "@context": "https://www.w3.org/ns/activitystreams", 
      "author": {
        "displayName": "Pegmode", 
        "github": "https://github.com/Pegmode", 
        "host": "http://192.168.1.76:5000/", 
        "id": 5, 
        "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4", 
        "type": "author", 
        "url": "http://192.168.1.76:5000/authors/5"
      }, 
      "object": "http://192.168.1.76:5000/authors/5/posts/5", 
      "summary": "Pegmode Liked your post", 
      "type": "Like"
    }
```
---
### Remove inbox
- Description: As an authenticated author, completely clear inbox
- URI: `/authors/<int:author_id>/inbox`
- Method: DELETE
- Auth required: Yes

Response:
- Not Authed: `401 Unauthorized`
- On valid: `200 OK`

---
### get post like
- Description: Get a post's likes
- URI: `/authors/<int:author_id>/posts/<int:post_id>/likes`
- Method: GET
- Auth required: NO

Response:
```json
{
  "likes": [
    {
      "@context": "https://www.w3.org/ns/activitystreams", 
      "author": {
        "displayName": "Pegmode", 
        "github": "https://github.com/Pegmode", 
        "host": "http://192.168.1.76:5000/", 
        "id": 5, 
        "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4", 
        "type": "author", 
        "url": "http://192.168.1.76:5000/authors/5"
      }, 
      "object": "http://192.168.1.76:5000/authors/5/posts/2", 
      "summary": "Pegmode Liked your post", 
      "type": "Like"
    }, 
    {
      "@context": "https://www.w3.org/ns/activitystreams", 
      "author": {
        "displayName": "dalidia", 
        "github": "https://github.com/dalidia", 
        "host": "http://192.168.1.76:5000/", 
        "id": 3, 
        "profileImage": "https://avatars.githubusercontent.com/u/42719299?v=4", 
        "type": "author", 
        "url": "http://192.168.1.76:5000/authors/3"
      }, 
      "object": "http://192.168.1.76:5000/authors/3/posts/2", 
      "summary": "dalidia Liked your post", 
      "type": "Like"
    }
  ]
}
```
---
### create post like
- Description: As a logged in author, like a post.
- URI: `/authors/<int:author_id>/posts/<int:post_id>/likes`
- Method: PUT
- Auth required: NO

Response:
- Post does not exist: `404 Not Found`
- Post and Post author in uri does not match: `400 Bad Request`
- Author already liked post: `409 Conflict`
- On valid: `201 Created`
- Post is private and you do not have permission to view the post: `401 Unauthorized`

---
### remove post like
- Description: As a logged in author, remove your like on a post
- URI: `/authors/<int:author_id>/posts/<int:post_id>/likes`
- Method: DELETE
- Auth required: NO

Response:
- Post does not exist: `404 Not Found`
- Post and Post author in uri does not match: `400 Bad Request`
- Post has not been liked by current author: `404 Not Found`
- On valid: `204 No Content`
- Post is private and you do not have permission to view the post: `401 Unauthorized`

---
### get comment likes
- Description: Get a comment's likes
- URI: `/authors/<int:author_id>/posts/<int:post_id>/comments/<int:comment_id>/likes`
- Method: GET
- Auth required: NO
- 
Response:
```json
{
  "likes": [
    {
      "@context": "https://www.w3.org/ns/activitystreams", 
      "author": {
        "displayName": "Pegmode", 
        "github": "https://github.com/Pegmode", 
        "host": "http://192.168.1.76:5000/", 
        "id": 5, 
        "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4", 
        "type": "author", 
        "url": "http://192.168.1.76:5000/authors/5"
      }, 
      "object": "http://192.168.1.76:5000/authors/5/posts/1/comments/1", 
      "summary": "Pegmode Liked your comment", 
      "type": "Like"
    }
  ]
}
```

---
### add comment like
- Description: As a logged in author, add a like to a comment
- URI: `/authors/<int:author_id>/posts/<int:post_id>/comments/<int:comment_id>/likes`
- Method: PUT
- Auth required: NO

Response:
- Post does not exist: `404 Not Found`
- Comment does not exist: `404 Not Found`
- Post <=> Author or Post <=> Comment do not match: `404 Not Found`
- Post and Post author in uri does not match: `400 Bad Request`
- Comment has already been liked by current author: `409 Conflict`
- On valid: `201 Created`
- Post is private and you do not have permission to view the post: `401 Unauthorized`

---
### remove comment like
- Description: As a logged in author,  remove your like from a comment
- URI: `/authors/<int:author_id>/posts/<int:post_id>/comments/<int:comment_id>/likes`
- Method: PUT
- Auth required: NO

Response:
- Post does not exist: `404 Not Found`
- Comment does not exist: `404 Not Found`
- Post <=> Author or Post <=> Comment do not match: `404 Not Found`
- Post and Post author in uri does not match: `400 Bad Request`
- Comment has not been liked by current author: `404 Not Found`
- On valid: `204 No Content`
- Post is private and you do not have permission to view the post: `401 Unauthorized`


---
### get author liked
- Description: Get an author's likes
- URI: `/authors/<int:author_id>/liked`
- Method: GET
- Auth required: NO

Response:
```json
{
  "items": [
    {
      "@context": "https://www.w3.org/ns/activitystreams", 
      "author": {
        "displayName": "Pegmode", 
        "github": "https://github.com/Pegmode", 
        "host": "http://192.168.1.76:5000/", 
        "id": 5, 
        "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4", 
        "type": "author", 
        "url": "http://192.168.1.76:5000/authors/5"
      }, 
      "object": "http://192.168.1.76:5000/authors/5/posts/1/comments/1", 
      "summary": "Pegmode Liked your comment", 
      "type": "Like"
    }, 
    {
      "@context": "https://www.w3.org/ns/activitystreams", 
      "author": {
        "displayName": "Pegmode", 
        "github": "https://github.com/Pegmode", 
        "host": "http://192.168.1.76:5000/", 
        "id": 5, 
        "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4", 
        "type": "author", 
        "url": "http://192.168.1.76:5000/authors/5"
      }, 
      "object": "http://192.168.1.76:5000/authors/5/posts/2", 
      "summary": "Pegmode Liked your post", 
      "type": "Like"
    }, 
    {
      "@context": "https://www.w3.org/ns/activitystreams", 
      "author": {
        "displayName": "Pegmode", 
        "github": "https://github.com/Pegmode", 
        "host": "http://192.168.1.76:5000/", 
        "id": 5, 
        "profileImage": "https://avatars.githubusercontent.com/u/738053?v=4", 
        "type": "author", 
        "url": "http://192.168.1.76:5000/authors/5"
      }, 
      "object": "http://192.168.1.76:5000/authors/5/posts/5", 
      "summary": "Pegmode Liked your post", 
      "type": "Like"
    }
  ], 
  "type": "liked"
}
```


---
### Signup
- Description: Create an author using a github auth token
- URI: `/signup`
- Method: POST
- Auth required: No

Request format:
- http form: `token=USER_GIT_TOKEN`

Response:
- no token: `401 Unauthorized`
- already signed up: `400 Bad Request`
- On valid: `200 OK`

---
### Login
- Description: Login as a given user using that users github auth token
- URI: `/login`
- Method: POST
- Auth required: No

Request format:
- http form: `token=USER_GIT_TOKEN`


Response:
- no token: `401 Unauthorized`
- hasn't signed up yet: `400 Bad Request`
- On valid: `200 OK`


---
### Logout

- Description: Sign out as the currently logged in user
- URI: `/logout`
- Method: ANY_METHOD
- Auth required: Yes

Response:
- On valid: `200 OK`

---
### verify-login
- Description: Verify that the session is authenticated
- URI: `/logout`
- Method: GET
- Auth required: Yes

Response:
- On valid: `200 OK`