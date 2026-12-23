# EventHub

EventHub is a Django REST Framework API for managing events and seat reservations.

## How to run the project

These commands are for an Ubuntu or WSL terminal. Python and Docker Desktop should already be installed, and Docker Desktop's WSL integration should be enabled.

### 1. Clone the repository

```bash
git clone https://github.com/cvgoud7869/EventHub.git
cd EventHub
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Set up PostgreSQL

Make sure Docker Desktop is running and WSL integration is enabled.

**First-time setup:** Pull the PostgreSQL image, choose a password, and create the container:

```bash
docker pull postgres:16

read -r -s -p "Choose a PostgreSQL password: " POSTGRES_ADMIN_PASSWORD
echo

docker run -d \
  --name local-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD="$POSTGRES_ADMIN_PASSWORD" \
  -e POSTGRES_DB=postgres \
  -p 127.0.0.1:5433:5432 \
  -v local_postgres_data:/var/lib/postgresql/data \
  postgres:16

unset POSTGRES_ADMIN_PASSWORD
```

This creates a PostgreSQL container with the username `postgres` and the password you entered. Keep that password: you will also need it in EventHub's `.env` file.

Create a separate database for EventHub:

```bash
docker exec -it local-postgres createdb -U postgres -O postgres eventhub_db
```

**On later runs:** You do not need to pull the image, create the container, or create the database again. Start the existing container if it is stopped:

```bash
docker start local-postgres
```

### 5. Configure environment variables

Create a `.env` file beside `manage.py`. Set the database password and any other values required by `config/settings.py`. Use the same password you configured for the PostgreSQL container.

Make sure `.env` is listed in `.gitignore` so your password is not committed to Git.

### 6. Apply migrations and start the server

```bash
python manage.py migrate
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/`.

## API endpoints

### Events

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/events/` | List all events. |
| POST | `/api/events/` | Create an event. |
| GET | `/api/events/{id}/` | Retrieve one event by ID. |
| PUT | `/api/events/{id}/` | Update an event. |
| DELETE | `/api/events/{id}/` | Delete an event. |
| GET | `/api/events/?status=upcoming` | Filter events by status. |
| GET | `/api/events/?venue=mumbai` | Filter events by venue. |

### Reservations

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/reservations/` | List all reservations. |
| POST | `/api/reservations/` | Create a reservation for an event. |
| GET | `/api/reservations/{id}/` | Retrieve one reservation by ID. |
| GET | `/api/reservations/?event_id=1` | Filter reservations by event ID. |
| POST | `/api/reservations/{id}/cancel/` | Cancel a reservation. |


## Design decision

I put the event-dependent reservation checks inside `if event:`. The event may come from the request data or, during an update, from the existing reservation. This guard prevents the serializer from trying to access `status` or `available_seats` when there is no event.

For updates to an existing reservation on the same event, I also add its previously reserved seats back to the available count before checking the new seat count. This allows a valid seat-count change without incorrectly reporting overbooking.

## Postman screenshots

### Successful event creation — 201 Created

![Postman response showing successful event creation and 201 Created](Postman_screenshots/Successful_event_creation.png)

### Successful reservation — 201 Created

![Postman response showing a successful reservation and 201 Created](Postman_screenshots/Successful_reservation.png)

### Overbooking failure — 400 Bad Request

![Postman response showing an overbooking error and 400 Bad Request](Postman_screenshots/Overbooking_failure.png)

### Successful cancellation

![Postman response showing a successful reservation cancellation](Postman_screenshots/Successful_cancellation.png)