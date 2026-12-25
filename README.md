# 🎬 MovieReviewer

A modern, engaging, and dynamic full-stack movie review platform where users can discover films, read detailed overviews, check ratings, and share their personal critiques. Built with a **React** frontend, **Java Spring Boot** REST API backend, and **MongoDB**.

## 🚀 Tech Stack
* **Frontend:** React (Responsive UI, Rich Media Browsing, Dynamic State Management)
* **Backend:** Java, Spring Boot (RESTful API Architecture)
* **Database:** MongoDB (Spring Data MongoDB)

## ✨ Key Features
* **Seamless Film Discovery:** Responsive React interface with rich media assets for browsing films, viewing detailed overviews, and checking ratings.
* **User Critiques & Reviews:** Submit, retrieve, and display personal movie reviews in real time.
* **Layered REST Architecture:** Clean separation of concerns across Models, Repositories, Services, and REST Controllers.

## 📂 Project Structure
```text
MovieReviewer/
├── frontend/                     # React frontend application (UI components & pages)
└── backend/                      # Spring Boot REST API
    ├── MoviereviewApplication.java   # Main Spring Boot application entry point
    ├── Movie.java                    # Movie entity/document model
    ├── Reviews.java                  # Review entity/document model
    ├── MovieController.java          # REST endpoints for movie operations
    ├── ReviewController.java         # REST endpoints for submitting & fetching reviews
    ├── MovieService.java             # Business logic for movies
    ├── ReviewService.java            # Business logic for reviews
    ├── MovieRepository.java          # MongoDB data access layer for movies
    ├── ReviewRepo.java               # MongoDB data access layer for reviews
    └── MongoTestRunner.java          # Database connection & data verification runner
```

## ⚙️ Setup & Installation

### Prerequisites
* **Java Development Kit (JDK)** 17 or higher
* **Node.js & npm** (for the React frontend)
* **MongoDB** (Local instance or MongoDB Atlas cluster)

### 1. Backend Setup (Spring Boot)
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd MovieReviewer
   ```
2. **Configure MongoDB:**
   Update your MongoDB connection URI in `src/main/resources/application.properties`:
   ```properties
   spring.data.mongodb.uri=mongodb://localhost:27017/moviereviewer
   ```
3. **Run the Spring Boot server:**
   Run `MoviereviewApplication.java` from your IDE or via Maven:
   ```bash
   ./mvnw spring-boot:run
   ```

### 2. Frontend Setup (React)
1. **Navigate to the frontend directory and install dependencies:**
   ```bash
   cd frontend
   npm install
   ```
2. **Start the React development server:**
   ```bash
   npm start
   ```
   *(Ensure CORS is enabled in your Spring Boot controllers so the React app can communicate with your API.)*
