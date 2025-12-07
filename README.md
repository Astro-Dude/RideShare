# 🚀 RideShare Backend - Spring Boot Mini Project

A complete ride-sharing backend application built with **Spring Boot**, **MongoDB**, **JWT Authentication**, and comprehensive **input validation** and **exception handling**.

## 📋 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [API Endpoints](#api-endpoints)
- [Testing with CURL](#testing-with-curl)
- [Architecture](#architecture)

## ✨ Features

✅ User Registration & Login with JWT Authentication  
✅ Role-based Authorization (ROLE_USER, ROLE_DRIVER)  
✅ Passengers can request rides  
✅ Drivers can view and accept pending rides  
✅ Complete rides functionality  
✅ Input validation with Jakarta Bean Validation  
✅ Global exception handling  
✅ Clean architecture (Controller → Service → Repository)  
✅ BCrypt password encryption  
✅ MongoDB integration  
✅ **No Lombok** - Pure Java implementation for maximum compatibility

## 🛠 Tech Stack

- **Java 21** (Compatible with Java 25)
- **Spring Boot 3.2.0**
- **Spring Security** with JWT
- **MongoDB** (NoSQL Database)
- **Maven** (Build Tool)
- **JJWT 0.12.3** (JWT Token Library)
- **Jakarta Validation**

## 📁 Project Structure

```
src/main/java/org/example/rideshare/
├── config/
│   ├── JwtAuthenticationFilter.java
│   └── SecurityConfig.java
├── controller/
│   ├── AuthController.java
│   ├── RideController.java
│   ├── UserController.java
│   └── DriverController.java
├── dto/
│   ├── RegisterRequest.java
│   ├── LoginRequest.java
│   ├── AuthResponse.java
│   ├── CreateRideRequest.java
│   └── RideResponse.java
├── exception/
│   ├── BadRequestException.java
│   ├── NotFoundException.java
│   ├── ErrorResponse.java
│   └── GlobalExceptionHandler.java
├── model/
│   ├── User.java
│   └── Ride.java
├── repository/
│   ├── UserRepository.java
│   └── RideRepository.java
├── service/
│   ├── AuthService.java
│   └── RideService.java
├── util/
│   └── JwtUtil.java
└── RideShareApplication.java
```

## 📦 Prerequisites

Before running this project, ensure you have:

1. **Java 17 or higher** installed (tested with Java 25)
2. **MongoDB** running locally on port `27017`
   - Start MongoDB: `mongod`
   - Or use Docker: `docker run -d -p 27017:27017 mongo`
3. **IntelliJ IDEA** (recommended) or any Java IDE

## 🚀 Setup Instructions

### Method 1: Using IntelliJ IDEA (Recommended)

1. **Open IntelliJ IDEA**
2. **File → Open** → Select `d:\SpringBoot Project\rideshare`
3. Wait for Maven to sync dependencies (check bottom right corner)
4. **Make sure MongoDB is running**
5. Open `src/main/java/org/example/rideshare/RideShareApplication.java`
6. Click the **green play button** (▶️) next to the `main` method
7. Select **"Run 'RideShareApplication'"**

### Method 2: Using Maven Command Line

If you have Maven installed:

```bash
cd "d:\SpringBoot Project\rideshare"
mvn spring-boot:run
```

### Method 3: Using Maven Wrapper (No Maven Installation Required)

```bash
cd "d:\SpringBoot Project\rideshare"
.\mvnw.cmd spring-boot:run
```

The application will start on **http://localhost:8081**

## 🔌 API Endpoints

### Authentication Endpoints (Public)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register` | Register new user | ❌ |
| POST | `/api/auth/login` | Login and get JWT token | ❌ |

### User Endpoints (ROLE_USER)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/v1/rides` | Create a new ride request | ✅ JWT |
| GET | `/api/v1/user/rides` | Get all rides for logged-in user | ✅ JWT |
| POST | `/api/v1/rides/{rideId}/complete` | Complete a ride | ✅ JWT |

### Driver Endpoints (ROLE_DRIVER)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/v1/driver/rides/requests` | View all pending ride requests | ✅ JWT (ROLE_DRIVER) |
| POST | `/api/v1/driver/rides/{rideId}/accept` | Accept a ride request | ✅ JWT (ROLE_DRIVER) |

## 🧪 Testing with CURL

### PowerShell CURL Commands

#### 1. Register a User (Passenger)
```powershell
Invoke-WebRequest -Uri "http://localhost:8081/api/auth/register" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"username":"john","password":"1234","role":"ROLE_USER"}'
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzM4NCJ9...",
  "username": "john",
  "role": "ROLE_USER"
}
```

**📝 Save the `token` value!**

---

#### 2. Register a Driver
```powershell
Invoke-WebRequest -Uri "http://localhost:8081/api/auth/register" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"username":"driver1","password":"abcd","role":"ROLE_DRIVER"}'
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzM4NCJ9...",
  "username": "driver1",
  "role": "ROLE_DRIVER"
}
```

**📝 Save the driver's `token` too!**

---

#### 3. Login
```powershell
Invoke-WebRequest -Uri "http://localhost:8081/api/auth/login" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"username":"john","password":"1234"}'
```

---

#### 4. Create a Ride (User)
Replace `YOUR_USER_TOKEN` with the actual token:

```powershell
Invoke-WebRequest -Uri "http://localhost:8081/api/v1/rides" `
  -Method POST `
  -Headers @{"Authorization"="Bearer YOUR_USER_TOKEN";"Content-Type"="application/json"} `
  -Body '{"pickupLocation":"Koramangala","dropLocation":"Indiranagar"}'
```

**Response:**
```json
{
  "id": "693566362991ac5af1a6cbd5",
  "userId": "john",
  "driverId": null,
  "pickupLocation": "Koramangala",
  "dropLocation": "Indiranagar",
  "status": "REQUESTED",
  "createdAt": "2025-12-07T11:34:14.581+00:00"
}
```

**📝 Save the `id` value!**

---

#### 5. View Pending Rides (Driver)
```powershell
Invoke-WebRequest -Uri "http://localhost:8081/api/v1/driver/rides/requests" `
  -Method GET `
  -Headers @{"Authorization"="Bearer YOUR_DRIVER_TOKEN"}
```

---

#### 6. Accept a Ride (Driver)
Replace `RIDE_ID` and `YOUR_DRIVER_TOKEN`:

```powershell
Invoke-WebRequest -Uri "http://localhost:8081/api/v1/driver/rides/RIDE_ID/accept" `
  -Method POST `
  -Headers @{"Authorization"="Bearer YOUR_DRIVER_TOKEN"}
```

**Response:**
```json
{
  "id": "693566362991ac5af1a6cbd5",
  "userId": "john",
  "driverId": "driver1",
  "pickupLocation": "Koramangala",
  "dropLocation": "Indiranagar",
  "status": "ACCEPTED",
  "createdAt": "2025-12-07T11:34:14.581+00:00"
}
```

---

#### 7. Complete a Ride
```powershell
Invoke-WebRequest -Uri "http://localhost:8081/api/v1/rides/RIDE_ID/complete" `
  -Method POST `
  -Headers @{"Authorization"="Bearer YOUR_USER_TOKEN"}
```

**Response:**
```json
{
  "id": "693566362991ac5af1a6cbd5",
  "userId": "john",
  "driverId": "driver1",
  "pickupLocation": "Koramangala",
  "dropLocation": "Indiranagar",
  "status": "COMPLETED",
  "createdAt": "2025-12-07T11:34:14.581+00:00"
}
```

---

#### 8. Get User's Rides
```powershell
Invoke-WebRequest -Uri "http://localhost:8081/api/v1/user/rides" `
  -Method GET `
  -Headers @{"Authorization"="Bearer YOUR_USER_TOKEN"}
```

---

### Automated Test Script

Save this as `test-api.ps1` and run it:

```powershell
# Register User
Write-Host "1. Registering User..." -ForegroundColor Cyan
$userResp = Invoke-WebRequest -Uri "http://localhost:8081/api/auth/register" -Method POST -Headers @{"Content-Type"="application/json"} -Body '{"username":"testuser","password":"1234","role":"ROLE_USER"}'
$userJson = $userResp.Content | ConvertFrom-Json
$userToken = $userJson.token
Write-Host "✓ User registered: $($userJson.username)" -ForegroundColor Green

# Register Driver
Write-Host "`n2. Registering Driver..." -ForegroundColor Cyan
$driverResp = Invoke-WebRequest -Uri "http://localhost:8081/api/auth/register" -Method POST -Headers @{"Content-Type"="application/json"} -Body '{"username":"testdriver","password":"abcd","role":"ROLE_DRIVER"}'
$driverJson = $driverResp.Content | ConvertFrom-Json
$driverToken = $driverJson.token
Write-Host "✓ Driver registered: $($driverJson.username)" -ForegroundColor Green

# Create Ride
Write-Host "`n3. Creating Ride..." -ForegroundColor Cyan
$rideResp = Invoke-WebRequest -Uri "http://localhost:8081/api/v1/rides" -Method POST -Headers @{"Authorization"="Bearer $userToken";"Content-Type"="application/json"} -Body '{"pickupLocation":"Koramangala","dropLocation":"Indiranagar"}'
$rideJson = $rideResp.Content | ConvertFrom-Json
$rideId = $rideJson.id
Write-Host "✓ Ride created with ID: $rideId" -ForegroundColor Green

# View Pending Rides
Write-Host "`n4. Viewing Pending Rides (Driver)..." -ForegroundColor Cyan
$pendingResp = Invoke-WebRequest -Uri "http://localhost:8081/api/v1/driver/rides/requests" -Method GET -Headers @{"Authorization"="Bearer $driverToken"}
Write-Host "✓ Pending rides retrieved" -ForegroundColor Green

# Accept Ride
Write-Host "`n5. Accepting Ride..." -ForegroundColor Cyan
$acceptResp = Invoke-WebRequest -Uri "http://localhost:8081/api/v1/driver/rides/$rideId/accept" -Method POST -Headers @{"Authorization"="Bearer $driverToken"}
Write-Host "✓ Ride accepted by driver" -ForegroundColor Green

# Complete Ride
Write-Host "`n6. Completing Ride..." -ForegroundColor Cyan
$completeResp = Invoke-WebRequest -Uri "http://localhost:8081/api/v1/rides/$rideId/complete" -Method POST -Headers @{"Authorization"="Bearer $userToken"}
Write-Host "✓ Ride completed" -ForegroundColor Green

# View User Rides
Write-Host "`n7. Viewing User Rides..." -ForegroundColor Cyan
$userRidesResp = Invoke-WebRequest -Uri "http://localhost:8081/api/v1/user/rides" -Method GET -Headers @{"Authorization"="Bearer $userToken"}
Write-Host "✓ User ride history retrieved" -ForegroundColor Green

Write-Host "`n🎉 All tests completed successfully!" -ForegroundColor Green
```

## 🏗 Architecture

### Entity Relationship

```
┌─────────────────┐         ┌─────────────────┐
│      USER       │         │     DRIVER      │
│  (ROLE_USER)    │         │ (ROLE_DRIVER)   │
└────────┬────────┘         └────────┬────────┘
         │                           │
         │ requests                  │ accepts
         │                           │
         ▼                           ▼
    ┌────────────────────────────────────┐
    │             RIDE                   │
    ├────────────────────────────────────┤
    │ userId     → USER.id              │
    │ driverId   → DRIVER.id            │
    │ status     → REQUESTED/ACCEPTED/  │
    │              COMPLETED             │
    └────────────────────────────────────┘
```

### Request Flow

```
Client Request
     ↓
JWT Filter (validates token)
     ↓
Security Config (checks roles)
     ↓
Controller (validates input)
     ↓
Service (business logic)
     ↓
Repository (MongoDB operations)
     ↓
Response
```

### Ride Lifecycle

```
REQUESTED → ACCEPTED → COMPLETED
   (User)    (Driver)   (User/Driver)
```

## 🔒 Security Features

1. **Password Encryption**: BCrypt hashing for all passwords
2. **JWT Authentication**: Stateless authentication with JWT tokens
3. **Role-based Authorization**: Different permissions for users and drivers
4. **Input Validation**: Jakarta Bean Validation on all DTOs
5. **Global Exception Handling**: Consistent error responses
6. **Circular Dependency Resolution**: `@Lazy` annotation for proper bean initialization

## 🎯 Validation Rules

### Registration
- Username: 3-50 characters, required
- Password: minimum 4 characters, required
- Role: must be "ROLE_USER" or "ROLE_DRIVER"

### Ride Creation
- Pickup Location: required, not blank
- Drop Location: required, not blank

## 📝 Error Response Format

```json
{
  "error": "VALIDATION_ERROR",
  "message": {
    "pickupLocation": "Pickup location is required"
  },
  "timestamp": "2025-12-07T12:00:00"
}
```

## 🎓 Learning Objectives Covered

✅ Spring Boot application setup  
✅ MongoDB integration with Spring Data  
✅ JWT authentication implementation  
✅ Role-based authorization  
✅ Input validation with Jakarta Validation  
✅ Global exception handling  
✅ Clean architecture pattern  
✅ RESTful API design  
✅ DTO pattern  
✅ Repository pattern  
✅ Dependency injection without Lombok  

## 🐛 Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running: `mongod`
- Check connection string in `application.properties`
- Default: `mongodb://localhost:27017/rideshare_db`

### JWT Token Issues
- Tokens expire after 24 hours
- Make sure to include `Bearer ` prefix in Authorization header
- Check token is copied completely without line breaks

### Circular Dependency Error
- Already resolved with `@Lazy` annotation in `JwtAuthenticationFilter`
- If you see this error, ensure you're using the latest code

### Java Version Compatibility
- Project uses Java 21 target but works with Java 25
- If you have issues, ensure your IDE is using the correct JDK

## 📞 Support

For issues or questions:
1. Check MongoDB is running
2. Verify JWT token is included in Authorization header
3. Ensure correct role for protected endpoints
4. Check application logs for detailed error messages

## 🎉 Project Status

**✅ FULLY FUNCTIONAL AND TESTED**

All features have been implemented and tested:
- ✅ User and Driver registration
- ✅ JWT authentication and authorization
- ✅ Ride creation, acceptance, and completion
- ✅ Role-based access control
- ✅ Input validation and error handling
- ✅ MongoDB persistence

---

**Built with ❤️ as a Spring Boot learning project**

**No Lombok** - Pure Java implementation for maximum compatibility across all Java versions and IDEs.
