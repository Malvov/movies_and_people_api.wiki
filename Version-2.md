# README
Ruby on Rails API for movies and people database, version 2.

Basically, the endpoints are the same as version 1 but the adding the slug _v2_ as usual.

## 1. Endpoints
### 1.1 People
#### 1.1.1 GET /api/v2/people
	People list, params: ?term for searching
#### 1.1.2 GET /api/v2/people/:id
	Shows person with :id
#### 1.1.3 PUT /api/v2/people/:id
	Updates person with :id
#### 	1.1.4 DELETE /api/v2/people/:id
	Destroys person with :id
#### 1.1.5 POST /api/v2/people
	Creates person, params: first_year, last_year, aliases, person_movies_attributes (movie_id, person_role)
### 1.2 Movies
#### 1.2.1 GET /api/v2/movies
	Movies list, params: ?term for searching
#### 1.2.2 GET /api/v2/movies/:id
	Shows movie with :id
#### 1.2.3 PUT /api/v2/movies/:id
	Updates movie with :id
#### 	1.2.4 DELETE /api/v2/movies/:id
	Destroys movie with :id
#### 1.2.5 POST /api/v2/movies
	Creates movie, params: title, release_year, person_movies_attributes (person_id, person_role)
	
### 1.3 Other
#### 1.3.1 POST /api/v2/user_token
	Returns a JWT token for authentication, params: auth[email], auth[password]
#### 1.3.2 POST /api/v2/signup
	Creates user, params: email, password, passord_confirmation
