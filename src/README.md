# Mergington High School Activities API

A super simple FastAPI application that allows students to view extracurricular activities and teachers to manage registrations.

## Features

- View all available extracurricular activities
- Teacher login to sign up and remove students
- Public view of activities and registered students

## Getting Started

1. Install the dependencies:

   ```
   pip install -r requirements.txt
   ```

2. Create `src/teachers.json` from the empty template:

   ```
   cp src/teachers.example.json src/teachers.json
   ```

   Add teachers to `teachers.json` as usernames mapped to password hashes. Generate a hash without echoing the password:

   ```
   python -c 'from getpass import getpass; from src.app import hash_password; print(hash_password(getpass("Teacher password: ")))'
   ```

   Paste the printed hash into `teachers.json`, for example:

   ```json
   {
     "teacher": "pbkdf2_sha256$600000$<salt>$<hash>"
   }
   ```

   The default credentials file is `src/teachers.json`. Set `TEACHER_CREDENTIALS_FILE` to use a separate file. The credentials file is git-ignored; do not commit real teacher credentials or password hashes.

3. Run the application from the repository root:

   ```
   uvicorn src.app:app --reload
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

In production, serve the app over HTTPS and set `COOKIE_SECURE=true`. Sessions are held in memory and expire after eight hours, so run a single app worker; restarting the app signs teachers out.

## API Endpoints

| Method | Endpoint                                                          | Description                                                         |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Public list of activities and participants                           |
| POST   | `/auth/login`                                                     | Sign in with a teacher username and password                         |
| GET    | `/auth/me`                                                        | Check the current teacher session                                    |
| POST   | `/auth/logout`                                                    | Sign out and invalidate the session                                  |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | (Teacher only) Register a student                                    |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | (Teacher only) Remove a student                                   |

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
