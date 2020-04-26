Users:
* `GET /api/users` - returns user data, either currentuser or coach
* `POST /api/users` - create a new user 


Session:
* `POST /api/session` - to log in a user
* `DELETE /api/session` - to log out a user


Coaches:
* `GET /api/users/:coach_id` - returns a coaches data


CoachingSession
* `POST /api/coachingSession` - to create a new coach session 
* `DELETE /api/coachingSession` - to cancel a coaching session
* `PATCH /api/coachingSession` - to edit a session time


Reviews
* `POST /api/:coach_id/:sport_id/:review_id` - to create a new review 
* `GET /api/:coach_id/:sport_id/:review_id` - to view previous reviews