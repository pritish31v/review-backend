# Movie Review Backend API

A RESTful backend API built with Node.js, Express, and MongoDB Atlas for creating, reading, updating, and deleting movie reviews.

## Tech Stack
- **Node.js** & **Express.js**
- **MongoDB Atlas** (official `mongodb` driver)
- **CORS** for cross-origin requests
- **dotenv** for environment variables

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/pritish31v/review-backend.git
   cd review-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the root directory and add your MongoDB Atlas connection string:
   ```env
   MONGO_URI=your_mongodb_atlas_connection_string
   ```

4. **Start the server**
   ```bash
   node index.js
   ```
   The server runs on `http://localhost:8000`.

## API Endpoints

Base URL: `/api/v1/reviews`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/movie/:id` | Get all reviews for a specific movie |
| `POST` | `/new` | Add a new review |
| `GET` | `/:id` | Get a single review by review ID |
| `PUT` | `/:id` | Update an existing review |
| `DELETE` | `/:id` | Delete a review |

### Sample `POST` Payload
```json
{
  "movieId": 550,
  "user": "Pritish",
  "review": "An absolute masterpiece with great pacing and an unforgettable twist."
}
```
