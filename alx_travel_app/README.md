# ALX Travel App 0x00

This project models travel listings, bookings, and reviews in Django.

## Models
- **Listing**: Travel destination with price
- **Booking**: Reservations by users
- **Review**: User feedback on listings

## API Endpoints

- `GET /api/listings/`
- `POST /api/listings/`
- `GET /api/bookings/`
- `POST /api/bookings/`
- ...

## API Documentation

- Swagger UI: [http://localhost:8000/swagger/](http://localhost:8000/swagger/)

## Seed the Database
To populate the database with sample data:

```bash
python manage.py seed