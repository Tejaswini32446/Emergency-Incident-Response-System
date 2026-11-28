# Emergency Incident Response & Rescue Resource Allocation System

## Project Overview

The **Emergency Incident Response & Rescue Resource Allocation System** is a microservices-based application designed to manage emergency incidents and efficiently allocate rescue resources.

The system uses independent services for authentication, incident management, resource management, and response tracking. It uses service discovery and an API Gateway to enable communication between services.

## Technologies Used

- Java 17
- Spring Boot
- Spring Cloud
- Spring Cloud Netflix Eureka
- Spring Cloud Gateway
- Spring Security
- JWT Authentication
- Spring Data JPA
- PostgreSQL
- OpenFeign
- Maven
- Postman

## Microservices Architecture

The project consists of six services:

| Service | Responsibility | Port |
|---|---|---:|
| RescueRegistry | Eureka Service Discovery | 8992 |
| SecureAccess | Authentication and JWT Security | 8980 |
| IncidentService | Incident Management | 8768 |
| ResourceService | Rescue Resource Management | 8586 |
| ResponseService | Emergency Response Tracking | 8245 |
| MS-API-GATEWAY | API Gateway and Routing | 8766 |

## Key Features

- User registration and login.
- JWT-based authentication and role-based authorization.
- Create, view, update, and manage emergency incidents.
- Manage rescue resources.
- Identify available resources based on resource type.
- Automatically allocate suitable rescue resources for incidents.
- Track emergency response records.
- Service discovery using Eureka.
- Centralized API routing through Spring Cloud Gateway.
- Inter-service communication using OpenFeign.

## Database

PostgreSQL is used for persistent data storage.

The project uses separate databases for different services:

- `rescue_auth_db`
- `rescue_incident_db`
- `rescue_resource_db`
- `rescue_response_db`

## Example Emergency Workflow

1. A user registers and logs in.
2. An emergency incident is reported.
3. The IncidentService processes the incident.
4. An appropriate available rescue resource is identified.
5. The ResourceService assigns the resource.
6. The ResponseService records the response.
7. The incident status is updated.

## API Gateway Routes

The API Gateway provides centralized access to the microservices.

- `/auth/**` – Authentication
- `/test/**` – Protected test endpoints
- `/incidents/**` – Incident management
- `/resources/**` – Resource management
- `/responses/**` – Response management

## Running the Project

1. Install Java 17, Maven, and PostgreSQL.
2. Create the required PostgreSQL databases.
3. Configure database connection details using environment variables.
4. Start the RescueRegistry service.
5. Start SecureAccess, ResourceService, ResponseService, and IncidentService.
6. Start MS-API-GATEWAY.
7. Test the APIs using Postman.

**Note:** Configure your own local database credentials and JWT secret before running the services. Never commit passwords, tokens, or secret keys to GitHub.

## Testing

The REST APIs can be tested using Postman, including authentication, incident creation, resource allocation, and response tracking.

## Project Information

- **Project:** PS045 – Emergency Incident Response & Rescue Resource Allocation System
- **Course:** SOA Programming and Microservices
- **Team ID:** PS45-S-54-04

---

*Developed as an academic microservices project.*
