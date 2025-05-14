# 🚖 Uber Clone App

A backend API for a ride-sharing application similar to Uber. This project supports user and driver (captain) authentication, ride management, real-time fare estimation using Google Maps API, and location-based services. It is designed to be scalable, secure, and developer-friendly for mobile or web frontend integration.

---

## 🧾 Project Overview

The **Uber Clone App** is a RESTful backend API built to manage ride-sharing operations. It allows:

- Users to sign up, log in, create ride requests, and get fare estimates.
- Captains (drivers) to register with vehicle details, log in, and manage their rides.
- Integration with Google Maps API for geolocation, routing, and fare calculations.
- Token-based authentication using JWT.

This project is ideal for developers building ride-hailing platforms or studying scalable backend service design.

---

## ✨ Features

- ✅ User and Captain (Driver) Registration and Authentication (JWT)
- 📄 Profile management for users and captains
- 🚘 Vehicle management for captains
- 🗺️ Google Maps integration: Geocoding, route distance, and address suggestions
- 💰 Real-time fare calculation and ride creation
- 🔐 Secure endpoints using JWT-based access control
- 📦 Clean REST API structure for frontend integration

---

## 📁 Project Structure

uber-clone-app/

 * controllers/         
*  middleware/          
*  models/              
*  routes/              
*  utils/               
*  config/              
*  .env                 
*  app.js               
*  server.js            
*  package.json         

client/
 * assets/
*  components/
*  context/
*  pages/
*  App.css
*  App.jsx
*  index.css
*  main.jsx

## ⚙️ Installation

*  Clone the repository to your local machine.
*  Set up a local server environment (e.g., MongoDB Compass).
*  Import the database file into your MongoDB server.
*  Update the database connection settings in the configuration files.
*  Open the project in your browser using the local server URL.

**🚀 Usage Guide**
* After starting the server:

* Use tools like Postman or cURL to test endpoints.

* Register a new user or captain via POST /users/register or POST /captains/register.

* Login via /users/login or /captains/login to receive a JWT.

* Access authenticated routes using the Authorization: Bearer <token> header.

* Interact with maps via /maps/get-coordinates, /maps/get-distance-time, and /maps/get-suggestions.

* Create rides and calculate fares using the /rides endpoints.

**⚙️ Technologies Used**
* Node.js & Express.js – Server framework

* MongoDB & Mongoose – NoSQL database

* JWT – Secure authentication

* Google Maps API – Address, route, and fare calculations

* dotenv – Environment variable management

* Postman – API testing


**🤝 How to Contribute**
We welcome contributions! Here’s how you can help:

* Fork the repository
* Create a new branch:
* Commit your changes:
* Push to your branch:
* Open a Pull Request and describe your changes.
Make sure your code follows the existing project style and includes necessary documentation and test coverage.

**📄 License**
This project is licensed under the MIT License – see the LICENSE file for details.