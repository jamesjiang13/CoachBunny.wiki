### HTML
* `GET /StaticPageController#root`

### API Endpoints
Users:
* `POST /api/users` - create a new user 

Session:
* `POST /api/session` - to log in a user
* `DELETE /api/session` - to log out a user

Sport:
* `GET /api/sports` - returns list of sports

Coaches:
* `GET /api/coaches` - returns all coach info of coaches of a particular sport
* `GET /api/coaches/:id` - returns  all coach info of a specific coach

CoachingSession:
* `GET /api/coaching_sessions` - returns all coaching sessions that a user has booked
* `GET /api/coaching_sessions/:id` - returns details for a specific coaching session, ie time/price/notes
* `POST /api/coaching_sessions` - to create a new coaching session  
* `DELETE /api/coaching_sessions/:id` - to cancel a coaching session
* `PATCH /api/coaching_sessions/:id` - to edit a session details, ie time

Reviews:
* `POST /api/:coach_id/:sport_id/:review_id` - to create a new review 
* `GET /api/:coach_id/:sport_id/:review_id` - to view previous reviews
