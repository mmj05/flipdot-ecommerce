# FlipDot — Full-Stack E-Commerce Platform

A full-stack e-commerce application with a **React** frontend and a **Spring Boot** REST API backend, deployable together via Docker Compose.

**Live Demo → [https://flipdot.onrender.com](https://flipdot.onrender.com)**

---

## Repository Structure

```
flipdot/
├── frontend/          # React 19 + Vite storefront
├── backend/           # Spring Boot 3 REST API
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

| **Container** | — | Docker|

---

## Features

- Product catalog with search, filtering, and pagination
- Shopping cart with guest support and auto-merge on login
- Multi-step checkout with Cash on Delivery and multiple payment methods
- JWT authentication with role-based access: **Customer**, **Seller**, **Admin**
- Seller dashboard — product management, order fulfillment, sales stats
- Admin panel — full platform control, category and product CRUD
- Address book, order history, and user profile management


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