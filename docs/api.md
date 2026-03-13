<!-- AUTODOCS:ROUTES_START -->
<!-- Managed by AutoDocs v1 — Changes may be overwritten -->
## ROUTES

This document describes the available routes in the API.

- Method: GET
- Path: /users/{userId}
- Short description: Retrieves user data for a specific user.
- Parameters:
  - name: userId
    - type: string
    - required: true
- Response example:
```json
{   "name": "John Doe",   "email": "john.doe@example.com" }
```
- Error codes:
  - 404: User not found.

SOURCE: docs/api.md:12-35
CONFIDENCE: High
<!-- AUTODOCS:ROUTES_END -->
