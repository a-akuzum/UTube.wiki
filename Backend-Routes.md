## HTML
* `GET /StaticPagesController#root` 

## users
* `GET /api/users/:id` - _user information_
* `POST /api/users` - _signup_

## session
* `POST /api/session` - _login_
* `DELETE /api/session` - _logout_

## videos
* `GET /api/videos/:id` -_video page_
* `GET /api/user/:user_id/videos` -_all videos for logged in user_
* `POST /api/videos` -_new video_
* `DELETE /api/videos/:id` -_delete video_
* `PATCH /api/videos/:id` -_edit video_

## comments
* `POST /api/comments` -_new comment_
* `DELETE /api/comments/:id` -_delete comment_
* `PATCH /api/comments/:id` -_edit comment_

## likes
* `POST /api/likes` -_video like_
* `DELETE /api/likes/:id` -_delete video like_
* `POST / api/comments/:comment_id/likes `- _create comment like_
* `DELETE / api/comments/:comment_id/likes/:id` - _delete comment like_

## bonus: subscriptions
* `POST / api/subscribe` -_new subscription_
* `DELETE / api/subscribe/:id` -_remove subscription_