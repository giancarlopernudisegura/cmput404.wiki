This brief overview is to assist others in understanding our API and the differences between the [spec](https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/project.org) and [our API endpoints](https://github.com/giancarlopernudisegura/cmput404/wiki/API-Endpoint-documentation).

- The inbox is automatically populated by creating resources eg: creating a like while logged in as an author automatically updates the author's followers' inboxes

- Likes are created with the `PUT` method through the `/authors/<int:author_id>/posts/<int:post_id>/likes` and `/authors/<int:author_id>/posts/<int:post_id>/comments/<int:comment_id>/likes` endpoints. 

- Likes must be explicitly removed with the 'DELETE' method through the `/authors/<int:author_id>/posts/<int:post_id>/likes` and `/authors/<int:author_id>/posts/<int:post_id>/comments/<int:comment_id>/likes` endpoints. 

- Many resource interaction require explicit authentication