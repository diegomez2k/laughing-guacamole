# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Teachers can log in (user icon, top right) to register and unregister students
- Students can view activities and participants without logging in

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Run the application:

   ```
   python app.py
   ```

3. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## Teacher Accounts

Teacher usernames and passwords are stored in [teachers.json](./teachers.json). Change the default passwords before using the app anywhere other than a local machine.

## API Endpoints

| Method | Endpoint                                                          | Description                                                                  |
| ------ | ----------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities with their details and current participant count         |
| POST   | `/auth/login`                                                     | Log in a teacher with `{"username": "...", "password": "..."}`, returns a token |
| GET    | `/auth/me`                                                        | Check the logged-in teacher (requires `Authorization: Bearer <token>`)       |
| POST   | `/auth/logout`                                                    | Log out the teacher and invalidate the token                                 |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Register a student for an activity (teacher login required)                  |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student from an activity (teacher login required)            |

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
