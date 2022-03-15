### Backend Routes

# users
GET /api/user/:id - returns a specific user
POST /api/user - sign up

# tracks
GET /api/tracks - returns tracks the user has uploaded
POST /api/tracks - creates a track
DELETE /api/track/:id - delete a track
GET /api/tracks/:id - returns a specific track

# likes
GET /api/user/likes - show the tracks the user has liked
POST /api/user/likes - user likes a track
DELETE /api/user/likes/:id - removes a track the user has liked

# playlists
GET /api/user/playlists - shows the playlists the user has created
GET /api/user/:id/playlists - shows the playlists a specific user has created
POST /api/user/playlists - user creates a playlist
PATCH /api/user/playlists/:id - user edits a specific playlist
DELETE /api/user/playlists/:id - user deletes a playlist

# comments
POST /api/tracks/:id/comments - post comment
DELETE /api/tracks/:id/comments/:commentId - delete comment