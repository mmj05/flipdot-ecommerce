# FlipDot — Full-Stack E-Commerce Platform

A full-stack e-commerce application with a **React** frontend and a **Spring Boot** REST API backend, deployable together via Docker Compose.

**Live Demo → [https://flipdot.onrender.com](https://flipdot.onrender.com)**

---

## Repository Structure

```
flipdot/
├── frontend/          # React 19 + Vite storefront
├── backend/           # Spring Boot 3 REST API
├── docker-compose.yml # Runs all services together
└── README.md
```

---

## Tech Stack

| | Frontend | Backend |
|---|---|---|
| **Language** | JavaScript (React 19) | Java 17 |
| **Framework** | Vite | Spring Boot 3.3.6 |
| **State** | Redux Toolkit | — |
| **Styling** | Tailwind CSS 3 | — |
| **Auth** | JWT (via Axios) | Spring Security + JWT |
| **Database** | — | PostgreSQL + JPA/Hibernate |

| **Container** | — | Docker + Docker Compose |

---

## Features

- Product catalog with search, filtering, and pagination
- Shopping cart with guest support and auto-merge on login
- Multi-step checkout with Cash on Delivery and multiple payment methods
- JWT authentication with role-based access: **Customer**, **Seller**, **Admin**
- Seller dashboard — product management, order fulfillment, sales stats
- Admin panel — full platform control, category and product CRUD
- Address book, order history, and user profile management

---

## Quick Start

### Prerequisites

- **Docker** and **Docker Compose**
- (For local dev) Node.js 18+, Java 17+, PostgreSQL

### Run with Docker Compose

```bash
# 1. Clone the repo
git clone https://github.com/your-username/flipdot.git
cd flipdot

# 2. Set up environment variables
cp .env.example .env
# Fill in POSTGRES_PASSWORD, SPRING_APP_JWTSECRET, etc.

# 3. Start all services
docker-compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8080 |
| PostgreSQL | localhost:5432 |

### Run Services Individually

**Backend only (with Docker DB):**
```bash
docker-compose up postgres
cd backend && ./mvnw spring-boot:run -Dspring-boot.run.profiles=docker
```

**Frontend only:**
```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

Create a `.env` file at the repo root:

```env
# Database
POSTGRES_PASSWORD=your-secure-password

# Backend
SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/ecommerce
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=your-secure-password
SPRING_APP_JWTSECRET=your-jwt-secret-key
SPRING_APP_JWTEXPIRATIONMS=3600000
SPRING_APP_JWTEXPIRATIONMSEXTENDED=2592000000
SERVER_PORT=8080

# Frontend
VITE_API_BASE_URL=http://localhost:8080
```

---

## Sub-Projects

| Directory | Description |
|---|---|
| [`frontend/`](./frontend) | React storefront — components, Redux slices, routing |
| [`backend/`](./backend) | Spring Boot API — controllers, JPA entities, JWT security, Docker setup |

See each sub-directory's README for detailed setup, project structure, and API reference.

---

## Deployment

The app is deployed on **Render**. For your own deployment:

- **Frontend** → Vercel, Netlify, or Render (static site)
- **Backend** → Render, Railway, or any Docker-capable host
- **Database** → Managed PostgreSQL (Render, Supabase, AWS RDS)

For production, update `.env` with live database credentials and a strong JWT secret.

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push and open a Pull Request

---

## License

MIT