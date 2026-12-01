
# 🎬 Le Grand Cinéma — Cinema Booking System

A Full Stack web application for cinema seat reservations, built with ASP.NET Core, Angular and PostgreSQL.

The project demonstrates business application development, software architecture, database management, reservation logic, automated testing and cloud deployment.

## 🌐 Live Demo

[Explore Le Grand Cinéma](https://le-grand-cinema.mangoforest-c8378103.francecentral.azurecontainerapps.io/films)

## Project Highlights

- Full Stack application development with .NET and Angular
- Movie browsing and cinema seat reservations
- REST API development and frontend integration
- PostgreSQL database integration
- Reservation logic and concurrency validation
- Automated reservation testing
- Docker containerization
- Cloud deployment on Microsoft Azure

## Tech Stack

| Domain | Technologies |
|---|---|
| Backend | C#, ASP.NET Core, REST APIs |
| Frontend | Angular, TypeScript, HTML, CSS |
| Database | PostgreSQL, Neon |
| Testing | Automated reservation tests |
| Containerization | Docker |
| Cloud | Microsoft Azure Container Apps |
| Version Control | Git, GitHub |
| Project Management | Trello |

## Architecture

```mermaid
flowchart LR
    A[Angular Frontend] <-->|REST API| B[ASP.NET Core API]
    B <--> C[(PostgreSQL)]
```

## Repository Structure

```text
cinema-booking-system/
├── backend/
│   └── Cinema.Api/
├── frontend/
├── tests/
├── docs/
├── Dockerfile
├── CinemaBookingSystem.sln
└── README.md
```

## Software Quality

The project includes reservation tests and concurrency validation, with particular attention to the consistency and reliability of the booking process.

## Deployment

The application is containerized with Docker and deployed on Microsoft Azure Container Apps, using PostgreSQL for data persistence.

Sensitive configuration and database credentials must be managed outside the source code.

## Development Practices

- Feature branches
- Pull requests and code integration
- Separation of frontend and backend
- Technical documentation
- Automated testing
- Secure configuration management

## Author

**Thai Bang HOANG**

Full Stack .NET / Angular Developer  
PhD in Computer Science and Telecommunications

- [Detailed Professional Resume](https://thaibanghoang.github.io/)
- [LinkedIn](https://www.linkedin.com/in/thaibanghoang/)
- [GitHub](https://github.com/ThaiBangHOANG)

---

Building reliable software. Delivering real value.
