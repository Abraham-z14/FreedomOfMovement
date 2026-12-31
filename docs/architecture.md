# Freedom of Movement - System Architecture

## Frontend

React and Vite provide the user interface.

React Router handles application navigation.
React Hooks manage client-side state.

Main screens:

- Welcome and authentication
- Personalized onboarding
- Dashboard
- Movement library
- Skill roadmap
- Training journal
- Readiness assessment

## Backend

Flask provides the REST API and application logic.

Blueprints organize endpoints by responsibility.

The service layer handles:

- Rule-based roadmap generation
- Experience point calculations
- Exercise difficulty evaluation
- Movement progression recommendations
- Session completion

## Database

PostgreSQL stores relational application data.
SQLAlchemy manages models and relationships.
Flask-Migrate manages database migrations.

## Authentication

Flask-Login manages session-based authentication.
Flask-Bcrypt handles password hashing.

Protected endpoints enforce ownership checks.
CSRF protection applies to state-changing requests.

## Frontend-Backend Communication

React sends HTTP requests to Flask using fetch.

During development, Vite proxies /api requests
to the Flask backend.

For deployment, the frontend and backend should
operate through a same-origin configuration.

## Testing

Pytest covers backend functionality.

Priority test cases:

- Registration and login
- Password hashing
- Unauthorized resource access
- Cross-user ownership protection
- CRUD operations
- Roadmap generation
- Difficulty scoring
- Duplicate XP prevention
- Session completion

Postman supports manual API testing.

## Design Philosophy

Keep the frontend responsible for presentation,
the backend responsible for business logic,
and the database responsible for persistent data.
