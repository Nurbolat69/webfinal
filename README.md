
# 📄 **Final Project Report**

---

## **Project Title**

**EndTerm NoSQL – Full-Stack E-commerce Application**

---

## **1. Introduction**

As part of the final project, a fully functional Full-Stack web application was developed. The system represents an e-commerce platform designed to manage users, products, categories, carts, orders, and reviews.

The application was built using Node.js, Express.js, and MongoDB Atlas. The project focuses on implementing a scalable REST API, authentication mechanisms, role-based authorization, and frontend integration.

---

## **2. Project Objective**

The primary objectives of the project include:

* Designing and implementing a RESTful API
* Integrating a NoSQL database (MongoDB Atlas)
* Implementing JWT-based authentication
* Applying Role-Based Access Control (RBAC)
* Creating a user-facing frontend interface
* Deploying the backend to a public cloud service

---

## **3. Technologies Used**

The following technologies were used:

* **Node.js** — Server-side runtime environment
* **Express.js** — Web application framework
* **MongoDB Atlas** — Cloud-based NoSQL database
* **Mongoose** — Object Data Modeling (ODM) library
* **JWT (JSON Web Token)** — Authentication
* **bcrypt** — Password hashing
* **HTML / CSS / JavaScript** — Frontend
* **Swagger** — API documentation
* **Render** — Backend deployment

---

## **4. System Architecture**

The application follows an **MVC (Model-View-Controller)** architecture:

* **Model** — Defines MongoDB schemas using Mongoose
* **View** — Represents the frontend user interface
* **Controller** — Handles business logic and request processing

Project structure:

* `models/` — Database schemas
* `controllers/` — Business logic
* `routes/` — API endpoints
* `middlewares/` — Authentication & authorization logic
* `public/` — Frontend static files

---

## **5. Database Design**

MongoDB Atlas was used as the NoSQL database solution.

The system uses a document-oriented data model. Relationships between entities are implemented using ObjectId references.

Main collections:

* Users
* Products
* Categories
* Cart
* Orders
* Reviews

---

## **6. Authentication Implementation**

JWT-based authentication was implemented:

1. The user registers or logs into the system
2. The server validates credentials
3. A JWT token is generated
4. The token is used for authorized requests

Passwords are securely stored using bcrypt hashing.

---

## **7. Authorization & RBAC**

Role-Based Access Control (RBAC) is applied:

* **User Role** — Browse products, manage cart, place orders
* **Admin Role** — Manage products and categories

Authorization logic is handled via middleware functions.

---

## **8. CRUD Operations**

CRUD functionality was implemented for core entities:

* Create (POST)
* Read (GET)
* Update (PUT / PATCH)
* Delete (DELETE)

Sensitive operations are restricted by role permissions.

---

## **9. Business Logic**

The system includes:

* Product management
* Category management
* Shopping cart functionality
* Order processing
* Review system

---

## **10. Frontend Integration**

The frontend was developed using HTML, CSS, and JavaScript.

The interface communicates with the backend via Fetch API. JWT tokens are stored client-side and included in authorization headers.

---

## **11. Deployment**

The backend application is deployed on **Render**.

MongoDB Atlas is used as the cloud database.

The application is accessible via a public URL.

---

## **12. Conclusion**

This project demonstrates the development of a Full-Stack web application using modern technologies. It includes REST API design, NoSQL database integration, authentication, authorization, and deployment.

The implementation reflects real-world backend and frontend interaction patterns.
