### Task Overview
Utkrusht is preparing an online event booking service to let users browse upcoming events and reserve multiple seats. While the FastAPI interface is fully functional and already handles event listing, booking logic, and basic seat management, the platform cannot serve real data until the core PostgreSQL schema and some initial data are provided. Your work will enable end-to-end booking, let users see which events are open or full, and support business reporting.

### Objectives
- Create a database structure that accurately represents the booking domain and supports the operations the API performs.
- Define relationships that ensure consistency between users, events, and booking records while reflecting real-world constraints.
- Populate the database with a representative set of sample entries that allow the existing API to demonstrate meaningful behaviors.
- Ensure the resulting schema and data allow the API to retrieve event information, accept bookings, and show user-specific booking histories reliably.
- Maintain data integrity and logical connections across all entities during typical API interactions.

### How to Verify
- Load the schema and sample data into the database and confirm everything initializes without structural or integrity errors.
- Exercise the existing API routes to ensure they return coherent information—for example, that event details and associated booking counts align with the stored data.
- Attempt standard booking operations and observe whether the system behaves predictably for available, limited, or no-capacity scenarios.
- Check whether user-specific queries correctly reflect their associated bookings and event details.
- Optionally inspect the database directly to confirm that relationships, data patterns, and record counts align with the requirements of the booking domain.

### Helpful Tips
- The FastAPI service and its API layer are already built and connected to PostgreSQL; your work focuses only on defining the data layer.
- Review the structure of the existing application to understand how the API expects the data to be organized.
- Think about how events, users, and bookings conceptually relate to each other in a typical booking system.
- The schema should reflect logical relationships, meaningful constraints, and clean separation of entities.
- Sample data should feel realistic and varied so the API routes can behave as expected when tested.
