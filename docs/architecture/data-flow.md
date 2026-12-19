# Task Data Flow

Standard request cycle for toolbar actions:

1. User triggers an action from the TaskFlow toolbar UI.
2. Frontend validates basic input and sends an HTTP JSON request.
3. Backend processes validation, updates state, and returns a status code.
4. UI updates optimistically or reconciles with the server response.

