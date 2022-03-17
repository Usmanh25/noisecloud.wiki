### users
- `GET /api/user/:id` - user show page
- `POST/api/users` - signup new user
- `PATCH /api/users/:id` - edit user profile

### session
- `POST /api/session` - login user
- `DELETE /api/session` - logout user

### tracks
- `GET /api/tracks` - return all tracks
- `GET /api/tracks/id` - return single track
- `GET /users/userid/tracks` - return tracks of specific user
- `POST/api/tracks` - upload track
- `PATCH /api/tracks/id` - edit track
- `DELETE /api/tracks/id` - delete track

### likes
- `GET/api/user/likes` - shows users liked tracks
- `POST /api/user/likes` - likes song
- `DELETE /api/user/likes/id` - unlikes song

### comments
- `POST /api/tracks/trackid/comments` - create comment
- `DELETE /api/tracks/trackid/comments/id` - delete comment

### follows
- `POST /api/follows` - follow user
- `DELETE /api/follows/id` - unfollow user

