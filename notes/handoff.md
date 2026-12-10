Symptom: Inventory unavailable; the API returned HTTP 500.
Evidence: [Paste the actual db log line showing that campus_stock does not exist.]
Cause: The app was configured to connect to campus_stock, but PostgreSQL created campus_store.
Fix: Changed PGDATABASE from campus_stock to campus_store in compose.yaml.
Result: The same GET /api/inventory request now returns HTTP 200 with the equipment JSON list.
