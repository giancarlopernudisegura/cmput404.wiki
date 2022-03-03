# API Documentation

## Endpoints Overview

| URI | Methods| auth required | Description | 
| ----------- |----------- | ----------- | ----------- |
| `/authors`    |GET  | |Get all authors  |
| `/authors/<int:author_id>`|GET | |Get a single author|
| `/authors/<int:author_id>/posts/<int:post_id>`|GET| |Get a single post|
| `/authors/<int:author_id>/posts`|GET| | Get an authors posts|
| `/authors/<int:author_id>/posts`|POST | ✔ | Make a post|
| `/authors/<int:author_id>/posts/<int:post_id>`|POST, PUT, DELETE | ✔| Modify, create or delete a post|
| `/authors/<int:author_id>/posts/<int:post_id>/comments`|GET| | Get a post's comments|
| `/authors/<int:author_id>/posts/<int:post_id>/comments`|POST|✔ | Create a comment on a post|
| `/authors/<int:author_id>/followers`|GET| | Get an authors followers|
| `/authors/<int:author_id>/followers/<int:follower_id>`|GET| | Check if an author is a follower|
| `/authors/<int:author_id>/followers/<int:follower_id>`|DELETE|✔ | Stop following an author|
| `/authors/<int:author_id>/followers/<int:follower_id>`|PUT|✔ | Star following an author|
| `/signup`|POST| | Sign up using github auth token|
| `/login`|POST| | Sign in using github auth token|
| `/logout`|| | Sign out current user|