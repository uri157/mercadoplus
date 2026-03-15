# MercadoPlus

**MercadoPlus** is a MercadoLibre-style e-commerce platform built as an academic team project.

The system was designed as a **multi-client architecture** where different applications consume the same backend API.

My main responsibility in the project was the **design and implementation of the backend API**, including authentication, catalog management, shopping flow, transactions, and email notifications.

The project demonstrates how a single backend service can support multiple clients.

---

## System Architecture

MercadoPlus is composed of multiple components:

```

Clients
│
├── Web Frontend
├── Mobile Client (FlutterFlow)
│
▼
MercadoPlus API
│
▼
SQL Server Database

```

The **API acts as the central service**, exposing REST endpoints used by both the web and mobile clients.

---

## Repositories

### Backend API

**Repository:**  
https://github.com/uri157/mercadoplus-api

ASP.NET Core Web API responsible for:

- user accounts and authentication
- product catalog
- shopping cart logic
- transactions and purchases
- notifications
- email integration

**Tech stack**

- C#
- .NET 8
- ASP.NET Core
- Entity Framework Core
- SQL Server
- ASP.NET Core Identity
- JWT authentication
- Mailgun
- Swagger / OpenAPI

---

### Web Frontend

**Repository:**  
https://github.com/uri157/mercadoplus-frontend

Simple web client used to interact with the API.

Features include:

- browsing product catalog
- user authentication
- interacting with the shopping cart
- completing purchase flows

**Tech stack**

- HTML
- CSS
- JavaScript

---

### Mobile Client

A mobile client was also developed during the project using **FlutterFlow**, demonstrating how the same API could be consumed by different platforms.

---

## Features

The system includes core e-commerce capabilities:

### Catalog

- product publications
- category filtering
- product states
- photos

### Accounts

- user registration
- email confirmation
- login with JWT authentication
- role-based access

### Shopping Flow

- shopping cart
- transactions
- payment methods
- notifications

### Social Features

- product reviews
- publication visits tracking

---

## Project Context

MercadoPlus was developed as a **team academic project**.

My role focused on the **backend API**, which I designed and implemented end-to-end.

The frontend and mobile client were developed by teammates and integrated with the API.

---

## Repository Status

This project is preserved as a **legacy portfolio project** that reflects an early stage of my backend development journey.

It demonstrates:

- REST API design
- backend architecture with ASP.NET Core
- authentication and authorization
- database modeling with Entity Framework
- integration with external services

---

## License

Educational / demo project.

