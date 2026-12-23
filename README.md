# Interview Slot Management System — Backend (FSD-27)

## Live Links
* Backend: https://interview-slot-management-system-api-1.onrender.com
* Health check: https://interview-slot-management-system-api-1.onrender.com/api/health
* Swagger UI: https://interview-slot-management-system-api-1.onrender.com/swagger-ui.html

> Hosted on Render's free tier: after ~15 minutes idle the first request can take 30-60 seconds while the service wakes up.

## Project Overview
REST backend that lets **recruiters** publish interview slots and **candidates** book them.
Data lives in MongoDB, every API (except register/login/health) is protected by JWT, and the
critical business rule is enforced both in code and by the database:

> **A candidate can have only one active interview slot at a time. Any attempt to book a second one is rejected (HTTP 409).**

Extra guarantees: a slot can be taken by only one candidate (atomic claim, no double booking),
slot create/update/delete is limited to the owning recruiter and only while the slot is unbooked.

## Tech Stack
Java 21 · Spring Boot 3.3 · Spring Security (stateless JWT, role-based) · Spring Data MongoDB ·
jjwt 0.12 · Bean Validation · Maven · MongoDB (Atlas / local) · Docker (deployment)

## User Roles & Permissions
| Action | CANDIDATE | RECRUITER |
|---|:-:|:-:|
| Register / login | ✅ | ✅ |
| View available slots | ✅ | ❌ |
| Book a slot (one active at a time) | ✅ | ❌ |
| View own booking status / details, cancel own booking | ✅ | ❌ |
| Create / list / reschedule / delete own slots | ❌ | ✅ |
| View all candidate bookings | ❌ | ✅ |

Wrong role → `403`, missing/invalid token → `401`.

## API Endpoints
Send `Authorization: Bearer <token>` on every protected call. Dates `yyyy-MM-dd`, times `HH:mm`.

| Method | Endpoint | Role | Description |
|---|---|---|---|
| GET | `/api/health` | public | Health check |
| GET | `/` | public | Health check (same as /api/health) |
| POST | `/api/auth/register` | public | `{name,email,password,role}` → token |
| POST | `/api/auth/login` | public | `{email,password}` → token |
| GET | `/api/auth/me` | any | Current user |
| POST | `/api/slots` | RECRUITER | Create slot `{date,startTime,endTime}` |
| GET | `/api/slots/my` | RECRUITER | Own slots (AVAILABLE/BOOKED) |
| PUT | `/api/slots/{id}` | RECRUITER | Reschedule an unbooked slot |
| DELETE | `/api/slots/{id}` | RECRUITER | Delete an unbooked slot |
| GET | `/api/slots/available` | CANDIDATE | Currently available, future slots |
| POST | `/api/bookings` | CANDIDATE | Book a slot `{slotId}` (409 if already has an active one) |
| GET | `/api/bookings/my` | CANDIDATE | Booking history with status |
| GET | `/api/bookings/my/active` | CANDIDATE | Current active booking (404 if none) |
| DELETE | `/api/bookings/{id}` | CANDIDATE | Cancel own active booking, frees the slot |
| GET | `/api/bookings?status=ACTIVE` | RECRUITER | All candidate bookings (status optional) |

API docs (public): Swagger UI at `/swagger-ui.html`, OpenAPI JSON at `/v3/api-docs`.

Error format: `{ "timestamp", "status", "error", "message" }`

## Database Schema (MongoDB — database `interview_slot_db`)
```mermaid
erDiagram
    USERS ||--o{ SLOTS : "recruiter creates"
    USERS ||--o{ BOOKINGS : "candidate makes"
    SLOTS ||--o{ BOOKINGS : "is booked in"
    USERS { string _id PK string name string email UK string password string role }
    SLOTS { string _id PK string recruiterId FK date date time startTime time endTime string status string bookedByCandidateId }
    BOOKINGS { string _id PK string slotId FK string candidateId FK string recruiterId date slotDate string status datetime bookedAt }
```
* `users` — unique index on `email`; password stored as BCrypt hash.
* `slots` — `status`: `AVAILABLE | BOOKED`.
* `bookings` — `status`: `ACTIVE | CANCELLED | COMPLETED`; **unique partial index** on `candidateId`
  where `status = ACTIVE` (database-level enforcement of the one-active-slot rule).

## Environment Variables
| Name | Required | Example |
|---|:-:|---|
| `MONGODB_URI` | yes (prod) | `mongodb+srv://user:pass@cluster.mongodb.net/interview_slot_db` |
| `MONGODB_DATABASE` | no | `interview_slot_db` |
| `JWT_SECRET` | **yes** (≥ 32 chars) | long random string |
| `JWT_EXPIRATION_MS` | no | `86400000` |
| `CORS_ALLOWED_ORIGINS` | no | `https://your-frontend.com` (default `*`) |
| `APP_TIMEZONE` | no | `Asia/Kolkata` |
| `PORT` | no | `8080` |

## Run Locally
```bash
cd interview-slot-backend

# 1. MongoDB (Docker) – or use your Atlas URI
docker compose up -d

# 2. Environment (Linux/macOS)
export JWT_SECRET="change-this-to-a-long-random-string-of-at-least-32-chars"
export MONGODB_URI="mongodb://localhost:27018/interview_slot_db"
#   Windows PowerShell:  $env:JWT_SECRET="..." ; $env:MONGODB_URI="..."

# 3. Build and run (JDK 21 + Maven 3.9+)
mvn clean package
mvn spring-boot:run          # or: java -jar target/interview-slot-management-backend-1.0.0.jar
```
Server: http://localhost:8080 — check `GET /api/health`.

### Quick test with curl
```bash
BASE=http://localhost:8080
# or against the live deployment:
# BASE=https://interview-slot-management-system-api-1.onrender.com
# recruiter
curl -s -X POST $BASE/api/auth/register -H 'Content-Type: application/json' \
  -d '{"name":"Rita","email":"rita@x.com","password":"secret1","role":"RECRUITER"}'
# -> copy token as RTOKEN, then create a slot (use a future date)
curl -s -X POST $BASE/api/slots -H "Authorization: Bearer $RTOKEN" -H 'Content-Type: application/json' \
  -d '{"date":"2027-01-20","startTime":"10:00","endTime":"10:30"}'
# candidate
curl -s -X POST $BASE/api/auth/register -H 'Content-Type: application/json' \
  -d '{"name":"Chand","email":"chand@x.com","password":"secret1","role":"CANDIDATE"}'
curl -s $BASE/api/slots/available -H "Authorization: Bearer $CTOKEN"
curl -s -X POST $BASE/api/bookings -H "Authorization: Bearer $CTOKEN" -H 'Content-Type: application/json' -d '{"slotId":"<slotId>"}'
# booking a 2nd slot now returns 409
```

## Deployment (Render, Docker)
Create a **Web Service** from the GitHub repo with:

| Setting | Value |
|---|---|
| Language | Docker |
| Root Directory | `interview-slot-backend` (the folder containing `pom.xml` and `Dockerfile`) |
| Health Check Path | `/api/health` |

Set the environment variables listed above (`MONGODB_URI`, `JWT_SECRET`, `CORS_ALLOWED_ORIGINS`, ...).
In MongoDB Atlas, allow Render's IPs (Network Access -> `0.0.0.0/0` for the assignment).

## Folder Structure
```
src/main/java/com/time/interviewslot
├── config        SecurityConfig (JWT, RBAC, CORS), TimeConfig
├── controller    Auth, Slot, Booking, Health
├── dto           request/response records
├── exception     ApiException + GlobalExceptionHandler (JSON errors)
├── model         User, Slot, Booking + enums
├── repository    Spring Data Mongo repositories
├── security      JwtService, JwtAuthFilter
└── service       AuthService, SlotService, BookingService (business rules)
```
