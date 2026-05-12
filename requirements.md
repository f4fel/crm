# CRM MVP

## Goal

Build a simple web-based CRM system for small businesses.

The system should help managers store clients, contacts, leads, deals, tasks, notes, and activity history.

## Tech Stack

- Python
- Django
- SQLite for local development
- PostgreSQL for production later
- Django Templates
- Bootstrap or Tailwind later
- Docker later
- Nginx later

## Users

### Admin

Admin can:
- manage all users
- see all clients
- see all deals
- see all tasks
- edit all records
- delete records

### Manager

Manager can:
- see assigned clients
- create clients
- create contacts
- create leads
- create deals
- create tasks
- add notes

## Main Modules

1. Authentication
2. Users and roles
3. Companies
4. Contacts
5. Leads
6. Deals
7. Tasks
8. Notes
9. Activity history
10. Dashboard

## Main Entities

### Company

Fields:
- name
- phone
- email
- website
- address
- assigned_to
- created_at
- updated_at

### Contact

Fields:
- first_name
- last_name
- phone
- email
- position
- company
- created_at
- updated_at

### Lead

Fields:
- title
- source
- status
- company
- contact
- responsible_user
- created_at
- updated_at

Lead statuses:
- new
- in_progress
- qualified
- lost

### Deal

Fields:
- title
- company
- contact
- amount
- stage
- responsible_user
- expected_close_date
- created_at
- updated_at

Deal stages:
- new
- negotiation
- proposal_sent
- won
- lost

### Task

Fields:
- title
- description
- due_date
- status
- assigned_to
- company
- deal
- created_at
- updated_at

Task statuses:
- todo
- in_progress
- done
- canceled

### Note

Fields:
- text
- author
- company
- deal
- created_at

### ActivityLog

Fields:
- user
- action
- object_type
- object_id
- description
- created_at

## First MVP Version

The first version should allow:

1. User login and logout
2. Admin and manager roles
3. Creating companies
4. Creating contacts
5. Creating leads
6. Creating deals
7. Creating tasks
8. Adding notes
9. Viewing a simple dashboard
10. Using Django admin panel

## Development Rules

- Do not build everything at once.
- Work step by step.
- After each big feature, commit changes to Git.
- Keep code simple and readable.
- Prefer Django built-in tools before adding external libraries.
- Do not add React in the first version.
- Do not add microservices.
- Do not add complex integrations in MVP.