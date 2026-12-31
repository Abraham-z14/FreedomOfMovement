# Freedom of Movement

## Project 3: Full-Stack Application with Authentication

Author: Abraham Zarate

### Business Problem Scenario

Individuals interested in developing physical skills
may struggle to organize training goals, understand
exercise progressions, and maintain consistency.
Existing fitness tools may not accommodate the diverse
movement interests, experience levels, and personal
responsibilities of every individual.

Freedom of Movement proposes a gamified personal
development platform that combines training journals,
educational movement references, personalized skill
roadmaps, and adaptive progression recommendations.
Users will be encouraged to develop self-awareness,
consistency, and autonomy while pursuing movement
goals at an appropriate pace.

### Project Philosophy

Train for freedom, not punishment.

Everyone is welcome, regardless of experience.
Users are encouraged to challenge themselves,
understand their limitations, respect recovery,
and enjoy gradual personal development.

### Problem-Solving Process

1. Define user requirements, movement goals, and
   application scope.
2. Design database models, relationships, and REST
   API endpoints.
3. Implement Flask authentication, database models,
   validation, and ownership controls.
4. Build the React interface, onboarding, movement
   library, and training journal.
5. Implement rule-based roadmaps, difficulty scoring,
   XP rewards, and readiness assessments.
6. Test authentication, CRUD operations, resource
   ownership, and progression calculations.
7. Gather feedback, iterate, polish the interface,
   and prepare the final demonstration.

### Technical Approach

- Frontend: React, Vite, React Router
- Backend: Python, Flask
- Database: PostgreSQL, SQLAlchemy
- Authentication: Flask-Login sessions
- Password hashing: Flask-Bcrypt
- Database migrations: Flask-Migrate
- Testing: Pytest and Postman
- Version control: Git and GitHub

This architecture separates presentation, application
logic, and persistent data. Session authentication
supports account management and access control.

### Conceptual Architecture

User -> React frontend -> Flask REST API
     -> Application services -> PostgreSQL database

### Database Design

- Users own movement goals and training sessions.
- Training sessions contain individual exercise logs.
- Exercise logs reference shared movement definitions.
- Movements can have multiple prerequisites.
- Movement progress belongs to individual users.
- Readiness assessments document progression decisions.

### Adaptive Progression

Users rate individual exercises on four difficulty
levels. Scores generate recommendations to advance,
maintain, or regress exercise difficulty.

Readiness trials encourage users to evaluate their
technique and comfort before progressing. These
assessments do not guarantee exercise safety.

XP rewards participation independently of physical
skill proficiency.

### Timeline and Scope

Days 1-2: Requirements and architecture planning.
Days 3-5: Backend, database, and authentication.
Days 6-7: Core resources and CRUD operations.
Days 8-9: Frontend and personalized onboarding.
Day 10: Progression systems and roadmaps.
Day 11: MVP critique and feedback.
Days 12-13: Iteration, testing, and UI polish.
Day 14: Documentation, reflection, and presentation.

Estimated development time: 34 hours.

### Anticipated Challenges

Authentication security, resource ownership,
dependency compatibility, progression dependencies,
and prevention of duplicate experience points.

Research and testing will address these challenges
throughout development.

### Stretch Goals

Expanded quests, original educational animations,
additional disciplines, and public deployment.

### Supporting Documentation

- architecture.md
- database-schema.md
- diagrams/erd.md
- api-design.md
- development-plan.md

### Repository

https://github.com/Abraham-z14/FreedomOfMovement
