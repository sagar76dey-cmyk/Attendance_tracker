# Running the Attendance Tracker Project

## Plan
1. Start the backend (Spring Boot) on port 8080
2. Start the frontend (Python HTTP server) on port 5500
3. Verify both servers are running

## Instructions from README

### Backend
```bash
cd backend
mvn spring-boot:run
```

### Frontend
```bash
cd frontend
python3 -m http.server 5500
```

## Demo Credentials
| Role | ID | Password |
|------|-----|----------|
| Admin | ADM001 | admin123 |
| Teacher | TCH001 | teacher123 |
| Teacher | TCH002 | teacher123 |
| Student | STU001 (roll CSE21001) | student123 |