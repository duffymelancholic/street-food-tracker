# Street Food Tracker 🍢

A command-line interface application for tracking street food vendors and their dishes. Built with Python, SQLAlchemy ORM, and a user-friendly CLI.

## Features

- **Vendor Management**: Add, list, and manage street food vendors
- **Dish Tracking**: Add dishes to vendors with prices and ratings
- **Search & Filter**: Find cheapest dishes, top-rated dishes, and view vendor-specific menus
- **Data Validation**: Ensures data integrity with price and rating validation
- **Persistent Storage**: SQLite database with SQLAlchemy ORM

## Models

### Vendor
- `id`: Unique identifier
- `name`: Vendor name
- `location`: Vendor location
- `specialty`: Vendor's specialty cuisine

### Dish
- `id`: Unique identifier
- `name`: Dish name
- `price`: Dish price (must be > 0)
- `rating`: Dish rating (1-5 scale)
- `vendor_id`: Foreign key to Vendor

**Relationship**: One Vendor has many Dishes

## Setup Instructions

1. **Install dependencies**:
   ```bash
   pipenv install
   ```

2. **Activate virtual environment**:
   ```bash
   pipenv shell
   ```

3. **Initialize database**:
   ```bash
   python lib/db/seed.py
   ```

4. **Run the application**:
   ```bash
   python lib/cli.py
   ```

## Usage Example

```
Welcome to Street Food Tracker! 🍢

Please select an option:
1. Add a new vendor
2. List all vendors
3. Add a dish to a vendor
4. View all dishes from a vendor
5. Find cheapest dish
6. Find top-rated dish
7. Delete a vendor or dish
0. Exit

Enter your choice: 1

Adding a new vendor...
Enter vendor name: Taco Truck Tony
Enter vendor location: Downtown Food Court
Enter vendor specialty: Mexican Street Tacos

Vendor "Taco Truck Tony" added successfully!
```

## Project Structure

```
.
├── Pipfile              # Dependencies and virtual environment
├── Pipfile.lock         # Locked dependency versions
├── README.md           # This file
└── lib/
    ├── cli.py          # Main CLI interface
    ├── helpers.py      # Helper functions for CLI operations
    ├── debug.py        # Debug utilities
    └── db/
        ├── models.py   # SQLAlchemy ORM models
        └── seed.py     # Database seeding script
```

## Development Notes

- The application uses SQLite as the database
- All data validation is handled in the ORM models
- Error handling provides informative messages to users
- The CLI runs in a continuous loop until the user chooses to exit

## TODO

- [ ] Add database migrations with Alembic
- [ ] Implement search functionality
- [ ] Add data export features
- [ ] Create unit tests
- [ ] Add configuration file support 