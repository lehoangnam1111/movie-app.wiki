⬜✅

USE movie_app;

DELETE FROM users WHERE username = 'admin';
INSERT INTO users (email, name, date_of_birth, is_active, is_admin, is_content_admin, username, password_hash) 
VALUES ('admin', 'Admin', '2000-12-21', True, True, True, 'admin', '$2b$12$3TLgHhJR7s5o..LEVC1NS.t6xPLxJ65kr85pi8BHp5d7o4F1WXb7C');

# Movie List
✅ Create movie list

✅ Get my movie list

✅ Get public movie list

⬜ Update movie list (with authorization)

⬜ Delete movie list (with authorization)

# Movies
✅ Create movie with thumbnail

⬜ Get movie by id

✅ Update movie (with admin/content_admin authorization)

⬜ Delete movie (with admin/content_admin authorization) 

# Comments

⬜ Create comments

⬜ Get comments by movie id

⬜ Update comments

⬜ Delete comments

# Ratings
⬜ Create Rating

⬜ Get Rating by movie id

⬜ Update Rating

⬜ Delete Rating

# Images
✅ Images service for thumbnail and avatar

# Search
✅ Search movie by title, description, date, 

# Admin
✅ Allow movie watch without sign-in, but only count views from signed-in people 

⬜ Admin: Comment count/ Rating of each movie (timeline) 

⬜ Most watched genre/ movie (timeline) 

⬜ Admin: Live traffic timeline 

# Populate data
⬜ Movies