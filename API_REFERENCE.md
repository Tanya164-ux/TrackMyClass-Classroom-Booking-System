# TrackMyClass API Reference

## Base URL
```
http://localhost:3000
```

## Authentication
Client-side authentication via localStorage:
- `tmc_user`: User ID
- `tmc_role`: User role (faculty/admin)

## Endpoints

### GET Endpoints

#### `/api/classrooms`
Get all available classrooms
```json
Response:
{
  "success": true,
  "data": [
    {
      "id": 101,
      "name": "Room 101",
      "capacity": 60,
      "equipment": ["Projector", "Whiteboard"],
      "location": "Block B, 2nd Floor",
      "status": "vacant"
    }
  ]
}
```

#### `/api/schedules`
Get all bookings/schedules
```json
Response:
{
  "success": true,
  "data": [
    {
      "id": 1,
      "roomId": 101,
      "faculty": "Dr. Smith",
      "subject": "Database Systems",
      "startTime": 10,
      "endTime": 11,
      "day": 1,
      "status": "confirmed"
    }
  ]
}
```

#### `/api/schedule/:id`
Get a specific schedule by ID

#### `/api/faculty`
Get all faculty members
```json
Response:
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Dr. Smith",
      "department": "Computer Science",
      "email": "smith@geu.ac.in"
    }
  ]
}
```

#### `/api/dashboard`
Get dashboard summary
```json
Response:
{
  "success": true,
  "data": {
    "totalClassrooms": 5,
    "scheduledClasses": 3,
    "pendingBookings": 2
  }
}
```

#### `/api/faculty-location/:name`
Search for faculty location
```
GET /api/faculty-location/Smith
Response:
{
  "success": true,
  "data": {
    "name": "Dr. Smith",
    "location": "Block B, Room 201"
  }
}
```

#### `/api/search/classroom`
Search for classroom info
```
GET /api/search/classroom?roomId=101
Response:
{
  "success": true,
  "data": {
    "id": 101,
    "name": "Room 101",
    "capacity": 60,
    "equipment": ["Projector", "Whiteboard"],
    "schedule": [...]
  }
}
```

#### `/api/search/vacancy`
Check classroom vacancy
```
GET /api/search/vacancy?time=10&day=1
Response:
{
  "success": true,
  "time": 10,
  "day": 1,
  "data": [
    {
      "id": 102,
      "name": "Room 102",
      "capacity": 40,
      "equipment": ["Projector", "AC"],
      "location": "Block A, 1st Floor"
    }
  ]
}
```

### POST Endpoints

#### `/api/book`
Create a new booking request
```json
Request:
{
  "roomId": 101,
  "faculty": "Dr. Smith",
  "subject": "Database Systems",
  "startTime": 10,
  "endTime": 11,
  "day": 1
}

Response (Success):
{
  "success": true,
  "message": "Classroom booked successfully. Pending admin approval.",
  "data": {
    "id": 6,
    "roomId": 101,
    "faculty": "Dr. Smith",
    "subject": "Database Systems",
    "startTime": 10,
    "endTime": 11,
    "day": 1,
    "status": "pending"
  }
}

Response (Error):
{
  "success": false,
  "message": "Classroom not found / Time conflict detected / Invalid time range"
}
```

#### `/api/update`
Update booking status
```json
Request:
{
  "id": 6,
  "status": "confirmed"
}

Response (Success):
{
  "success": true,
  "message": "Booking status updated from pending to confirmed",
  "data": {
    "id": 6,
    "roomId": 101,
    "faculty": "Dr. Smith",
    "subject": "Database Systems",
    "startTime": 10,
    "endTime": 11,
    "day": 1,
    "status": "confirmed"
  }
}

Response (Error):
{
  "success": false,
  "message": "Booking not found"
}
```

## Status Codes

- **200**: Success
- **400**: Bad Request
- **404**: Not Found
- **500**: Server Error
- **501**: Unsupported Method

## Data Constraints

### Classroom
- id: 101-105
- capacity: 30-80
- equipment: Array of strings
- status: "occupied" or "vacant"

### Schedule/Booking
- roomId: Must exist in classrooms
- startTime: 0-23 (hour format)
- endTime: Must be > startTime
- day: 1-5 (Monday-Friday)
- status: "pending", "confirmed", "rejected", "cancelled"

### Faculty
- name: String
- department: String
- email: String

## Error Handling

All errors return JSON with structure:
```json
{
  "success": false,
  "message": "Error description"
}
```

## CORS
All endpoints have CORS enabled (Access-Control-Allow-Origin: *)
