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
* `POST /api/videos/:video_id/comments` -_new comment_
* `DELETE /api/videos/:video_id/comments/:id` -_delete comment_
* `PATCH /api/videos/:video_id/comments/:id` -_edit comment_

## likes
* `POST /api/videos/:video_id/likes` -_video like_
* `DELETE /api/videos/:video_id/likes/:id` -_delete video like_
* `POST /api/videos/:video_id/comments/:comment_id/likes` -_video's comment like_
* `DELETE /api/videos/:video_id/comments/:comment_id/likes/:id` -_delete video's comment like_

## bonus: subscriptions
* `POST / api/videos/:uploader_id/subscribe` -_new subscription_
* `DELETE / api/videos/:uploader_id/subscribe/:id` -_remove subscription_