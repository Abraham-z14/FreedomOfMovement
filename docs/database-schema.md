# Freedom of Movement - Database Design

## Overview

The application uses a relational PostgreSQL database
managed through SQLAlchemy.

Shared movement definitions are separated from
user-owned training records.

## 1. Users

- id: Primary key
- username: Unique
- email: Unique
- password_hash
- experience_level
- desired_attributes
- total_xp
- created_at

## 2. Movements

- id: Primary key
- name
- family
- category
- difficulty_level
- description
- technique_instructions
- breathing_instructions
- primary_muscle_groups
- secondary_muscle_groups
- reference_url

## 3. Movement Prerequisites

- movement_id: Foreign key to movements
- prerequisite_id: Foreign key to movements

Both fields form a composite primary key.

This table supports multiple prerequisites and
shared dependencies between movement goals.

## 4. Movement Goals

- id: Primary key
- user_id: Foreign key to users
- movement_id: Foreign key to movements
- status
- notes
- created_at
- completed_at

## 5. Training Sessions

- id: Primary key
- user_id: Foreign key to users
- session_date
- duration_minutes
- reflection
- energy_level
- status
- xp_awarded
- created_at

## 6. Exercise Logs

- id: Primary key
- session_id: Foreign key to training_sessions
- movement_id: Foreign key to movements
- sets
- repetitions
- duration_seconds
- difficulty_rating
- progression_delta
- notes

Duration or repetitions may be used depending
on the type of exercise.

## 7. Movement Progress

- id: Primary key
- user_id: Foreign key to users
- movement_id: Foreign key to movements
- progression_score
- proficiency_status
- updated_at

Each user has one progress record per movement.

## 8. Readiness Assessments

- id: Primary key
- user_id: Foreign key to users
- movement_id: Foreign key to movements
- checklist_responses
- outcome
- observations
- assessed_at

Assessments support informed progression decisions
but do not constitute medical clearance or a guarantee
of exercise safety.

## Progression Rules

- Too easy: +1.0
- A little easy: +0.5
- A little difficult: -0.5
- Too hard: -1.0

Positive thresholds recommend a readiness assessment.
Negative thresholds recommend an easier variation.

Progression requires user confirmation.

Character XP rewards participation and is separate
from movement proficiency.

## Data Integrity and Security

- Passwords must be securely hashed.
- User-owned records require authentication.
- Ownership must be verified on the backend.
- Movement prerequisites cannot reference themselves
  or create circular dependencies.
- Repeated submissions must not award duplicate XP.
- Progress records must be unique per user and movement.
- Exercise quantities must be validated.

## Scope

This document represents the proposed database design.
Field types, constraints, and migration details will
be finalized during backend implementation.
