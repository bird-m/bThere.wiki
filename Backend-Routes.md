## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

# API Endpoints
## `Users`
- `POST /api/users` - sign up


## `session`
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

## `forms`
- `GET /api/forms` - gets all the users forms and associated data (questions inputs, etc)
- `POST /api/forms` - creates a new form
- `GET /api/forms/:id` - gets a specific form and associated data (questions inputs, etc)
- `PATCH api/forms/:id` - edits an existing form
- `DELETE /api/forms/:id` - deletes a form

## `questions`
- `PATCH` /api/questions/:id
- `DELETE /api/questions/:id` - deletes a question

## responses
- `GET /api/forms/:id` - gets a single response set
- `POST /api/responses` - creates a new response