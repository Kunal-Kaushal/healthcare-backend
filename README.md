# Healthcare Backend

A backend system for a healthcare application built using Django, Django REST Framework and PostgreSQL. Users can register, log in and manage patient and doctor records. Doctors can also be assigned to patients.

This was built as part of an assignment.

## Tech stack

- Python 3
- Django
- Django REST Framework
- PostgreSQL
- djangorestframework-simplejwt (for JWT auth)
- python-decouple (for reading .env)

## Project structure

```
HealthCare/
├── healthcare/        # main project (settings, root urls)
├── accounts/          # register and login
├── patients/          # patient CRUD
├── doctors/           # doctor CRUD
├── mappings/          # patient-doctor mapping
├── manage.py
├── requirements.txt
└── .env               # (not committed)
```

Each app has its own models, serializers, views and urls.

## Setup

### 1. Clone the repo

```
git clone <repo-url>
cd HealthCare
```

### 2. Create a virtual environment and install dependencies

```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Setup PostgreSQL

Make sure PostgreSQL is installed and running. Then create a database:

```
createdb healthcare_db
```

### 4. Create a .env file

In the project root, create a file named `.env` with the following:

```
SECRET_KEY=your-django-secret-key
DEBUG=True
DB_NAME=healthcare_db
DB_USER=your_postgres_user
DB_PASSWORD=your_postgres_password
DB_HOST=localhost
DB_PORT=5432
```

You can copy the SECRET_KEY from `healthcare/settings.py` after running `startproject`, or generate a new one.

### 5. Run migrations

```
python manage.py migrate
```

### 6. Run the server

```
python manage.py runserver
```

The server will start at http://127.0.0.1:8000/

## API Endpoints

All endpoints expect and return JSON. Protected endpoints need a JWT token in the header:

```
Authorization: Bearer <access_token>
```

### Auth

| Method | URL | Description |
|--------|-----|-------------|
| POST | /api/auth/register/ | Register a new user |
| POST | /api/auth/login/ | Login and get JWT token |

Register body:
```
{
  "name": "John",
  "email": "john@test.com",
  "password": "pass1234"
}
```

Login body:
```
{
  "email": "john@test.com",
  "password": "pass1234"
}
```

Login response gives `access` and `refresh` tokens. Use the access token for all the routes below.

### Patients

| Method | URL | Description |
|--------|-----|-------------|
| POST | /api/patients/ | Add a new patient |
| GET | /api/patients/ | List patients created by the logged-in user |
| GET | /api/patients/{id}/ | Get a specific patient |
| PUT | /api/patients/{id}/ | Update a patient |
| DELETE | /api/patients/{id}/ | Delete a patient |

Patient body:
```
{
  "name": "Ravi",
  "age": 45,
  "gender": "M",
  "disease": "Diabetes",
  "phone": "9876543210",
  "address": "Delhi"
}
```

Gender choices: `M`, `F`, `O`.

### Doctors

| Method | URL | Description |
|--------|-----|-------------|
| POST | /api/doctors/ | Add a new doctor |
| GET | /api/doctors/ | List all doctors |
| GET | /api/doctors/{id}/ | Get a specific doctor |
| PUT | /api/doctors/{id}/ | Update a doctor |
| DELETE | /api/doctors/{id}/ | Delete a doctor |

Doctor body:
```
{
  "name": "Sharma",
  "specialization": "Cardiology",
  "phone": "9999999999",
  "email": "sharma@hospital.com",
  "experience_years": 10
}
```

### Mappings

| Method | URL | Description |
|--------|-----|-------------|
| POST | /api/mappings/ | Assign a doctor to a patient |
| GET | /api/mappings/ | Get all mappings |
| GET | /api/mappings/{patient_id}/ | Get all doctors assigned to a patient |
| DELETE | /api/mappings/delete/{id}/ | Remove a mapping |

Mapping body:
```
{
  "patient": 1,
  "doctor": 1
}
```

Note: `GET /api/mappings/<patient_id>/` and `DELETE /api/mappings/<id>/` would conflict on the same URL pattern, so the delete URL is kept under `/delete/`.

## Authentication

JWT is used for authentication via djangorestframework-simplejwt. After logging in, the response contains an `access` token (valid for 60 minutes) and a `refresh` token (valid for 1 day). Pass the access token in the Authorization header for all protected endpoints.

## Validation and errors

- Missing or invalid fields return `400 Bad Request` with the error details.
- Requests without a valid token return `401 Unauthorized`.
- Trying to access a record that does not exist (or belongs to another user, in case of patients) returns `404 Not Found`.
- A patient cannot be assigned the same doctor twice (returns `400` due to unique constraint).

## Testing

I tested all endpoints using Postman. Cases covered include:
- Register with valid and duplicate email
- Login with correct and wrong password
- Hitting protected endpoints without a token
- Creating, listing, updating and deleting patients and doctors
- Trying to access another user's patient
- Creating mappings with valid IDs, invalid IDs and duplicates

## Notes

- The default Django User model is used. The email is stored as the username so login works with email + password.
- `ALLOWED_HOSTS` is set to `*` for development. This should be restricted in production.
- `DEBUG` is read from the .env file and should be set to `False` in production.
