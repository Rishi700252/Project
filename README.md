<div align="center">

# Travel Listings & AI Trip Planner

**Full-stack travel platform combining property listings, reviews, interactive maps, Cloudinary media uploads, and AI-generated trip itineraries.**

![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-Templates-B4CA65?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

</div>

---

## Features

- **Listings CRUD** with server-side validation (`joi`), image uploads (`multer` + `cloudinary`), and interactive maps (`@mapbox/mapbox-sdk` / Google Maps JS loader)
- **User authentication & sessions** powered by Passport Local, `passport-local-mongoose`, and MongoDB session storage (`connect-mongo`)
- **Reviews & ratings** associated with listings and authenticated users
- **AI Trip Planner** generating custom itineraries using Google Generative AI (`@google/generative-ai`) — see [AI_Trip_Planner_Report.md](AI_Trip_Planner_Report.md) for details
- **Flash messages & rate limiting** via `connect-flash` and `express-rate-limit`

---

## Project Structure

```text
├── app.js                 # Express app, session, Passport, and router setup
├── cloudConfig.js         # Cloudinary storage configuration
├── middleware.js          # Auth & validation middleware
├── schema.js              # Joi validation schemas
├── controllers/           # Listings, reviews, trips, and users controllers
├── models/                # Mongoose models (Listing, Review, User, Itinerary)
├── routes/                # Express route modules
├── utils/                 # Async wrapper, error class, AI itinerary generator
├── init/                  # Sample seed data and DB initializer
├── public/                # Static CSS and client-side JS (map & form validation)
└── views/                 # EJS templates and layouts
```

---

## Getting Started

### Prerequisites

- Node.js `22.20.0` (see `package.json` `engines`)
- MongoDB Atlas (or local MongoDB) URI
- Cloudinary credentials (for image uploads)
- Google Generative AI API key (for AI itinerary generation)

### Setup

```bash
npm install
```

Create a `.env` file in the project root:

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret
# Add your Cloudinary, Mapbox/Maps, and Google AI keys as configured in cloudConfig.js & utils/
```

Run the application:

```bash
node app.js
```

---

## License

Licensed under the [MIT License](LICENSE).
