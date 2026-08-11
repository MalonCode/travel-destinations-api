# Travel Destinations REST API

A simple REST API built with **Python, Flask, Flask-SQLAlchemy, and SQLite** for managing travel destinations.

The API allows users to create, retrieve, update, and delete travel destinations.

## Features

* View all travel destinations
* View a single destination
* Add a new destination
* Update an existing destination
* Delete a destination
* SQLite database
* JSON responses
* RESTful HTTP methods

## Technologies Used

* Python
* Flask
* Flask-SQLAlchemy
* SQLAlchemy
* SQLite
* REST API
* JSON

## Project Structure


FLASK-API/
│
├── main.py
├── travel.db
├── README.md
└── api_env/


## Installation

### 1. Clone the repository


git clone <your-github-repository-url>
cd FLASK-API


### 2. Create a virtual environment


python3 -m venv api_env


### 3. Activate the virtual environment


source api_env/bin/activate

### 4. Install dependencies


pip install flask flask-sqlalchemy


### 5. Run the application

python main.py


The API will normally be available at:


http://127.0.0.1:5000


## API Endpoints

| Method | Endpoint             | Description          |
| ------ | -------------------- | -------------------- |
| GET    | `/`                  | API welcome message  |
| GET    | `/destinations`      | Get all destinations |
| GET    | `/destinations/<id>` | Get one destination  |
| POST   | `/destinations`      | Add a destination    |
| PUT    | `/destinations/<id>` | Update a destination |
| DELETE | `/destinations/<id>` | Delete a destination |

## API Examples

### Get all destinations

```http
GET /destinations
```

Example response:

```json
[
    {
        "id": 1,
        "destination": "Maasai Mara",
        "country": "Kenya",
        "rating": 4.8
    }
]
```

### Get one destination

```http
GET /destinations/1
```

### Add a destination

```http
POST /destinations
```

Request body:

```json
{
    "destination": "Maasai Mara",
    "country": "Kenya",
    "rating": 4.8
}
```

### Update a destination

```http
PUT /destinations/1
```

Request body:

```json
{
    "destination": "Nairobi National Park",
    "country": "Kenya",
    "rating": 4.6
}
```

### Delete a destination

```http
DELETE /destinations/1
```

## Database

The project uses SQLite through Flask-SQLAlchemy.

The database file is:

```text
travel.db
```

The main database model is:

```text
Destination
├── id
├── destination
├── country
└── rating
```

## Testing the API

You can test the API using tools such as:

* Browser — for GET requests
* curl
* Postman
* Insomnia

Example:

```bash
curl http://127.0.0.1:5000/destinations
```

## Future Improvements

Possible future improvements include:

* Input validation
* Better error handling
* Pagination
* Authentication and authorization
* Search and filtering
* PostgreSQL support
* Automated tests
* API documentation
* Deployment to a cloud platform

## Author
Danis Malon:
            Built as a learning project to practice building REST APIs with Flask and SQLAlchemy.
