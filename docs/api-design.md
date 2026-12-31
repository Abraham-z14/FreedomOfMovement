# Freedom of Movement - REST API Design

All backend endpoints use the /api prefix.
Requests and responses use JSON where appropriate.

## Authentication

POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
GET  /api/auth/csrf

Authentication uses Flask-Login sessions.
Passwords are hashed using Flask-Bcrypt.

## User Profile

GET   /api/profile
PATCH /api/profile

Stores onboarding preferences, experience level,
desired capabilities, and related profile data.

## Movement Library

GET /api/movements
GET /api/movements/{id}
GET /api/movements/{id}/prerequisites

Supports filtering by category, family, and difficulty.

Movement definitions are shared and read-only
for ordinary authenticated users.

## Movement Goals

GET    /api/goals
POST   /api/goals
GET    /api/goals/{id}
PATCH  /api/goals/{id}
DELETE /api/goals/{id}

Each goal belongs to the authenticated user.

## Training Sessions

GET    /api/sessions
POST   /api/sessions
GET    /api/sessions/{id}
PATCH  /api/sessions/{id}
DELETE /api/sessions/{id}

Training sessions begin as drafts.

## Exercise Logs

POST   /api/sessions/{id}/exercises
PATCH  /api/sessions/{id}/exercises/{log_id}
DELETE /api/sessions/{id}/exercises/{log_id}

Each exercise log belongs to a training session.

Exercise logs can be modified while the session
is a draft.

## Session Completion

POST /api/sessions/{id}/complete

Validates the session, updates movement progress,
and awards XP in one database transaction.

Repeated completion requests must not award
duplicate XP or progression points.

Completed exercise records are locked in the MVP.
Reflection notes may still be edited.
Draft sessions can be deleted.

## Progress and Roadmaps

GET /api/progress
GET /api/progress/{movement_id}
GET /api/roadmap
GET /api/dashboard

Roadmaps are generated using selected movement goals,
current proficiency, and prerequisite relationships.

## Readiness Assessments

GET  /api/assessments
POST /api/assessments

Records self-reported readiness checks and trial
outcomes before confirming movement progression.

## Security Requirements

- Protect private routes with authentication.
- Derive user identity from the authenticated session.
- Verify resource ownership on the server.
- Validate all incoming data.
- Use CSRF protection on state-changing requests.
- Never return password hashes or secret keys.
- Keep application secrets in environment variables.

## HTTP Response Codes

200: Successful request
201: Resource created
204: Resource deleted
400: Invalid request
401: Authentication required
403: Forbidden
404: Resource not found
409: Resource conflict
500: Internal server error

## Development Status

Proposed API contract. Endpoints will be implemented
and tested incrementally during development.
