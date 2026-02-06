# Spring Quiz Platform - Backend API

## 🎯 Description
**Backend Spring Boot** pour la plateforme de quiz éducative SignLearn. API REST complète avec gestion des utilisateurs, quiz, exercices, et intégration Google Images.

## 🏗️ Technologies
- **Framework:** Spring Boot 3.x
- **Database:** MySQL avec Spring Data JPA
- **Security:** Spring Security (JWT)
- **API:** RESTful endpoints
- **Integration:** Google Custom Search API

## 📁 Project Structure
src/main/java/esprit/tn
├── controller/ # REST Controllers
├── entity/ # JPA Entities
├── repository/ # Spring Data Repositories
├── service/ # Business Services
└── config/ # Configuration

## 🚀 Installation
1. **Clone:** `git clone https://github.com/aniiiisss123/quiz-platform-spring-backend.git`
2. **Database:** Create MySQL database `signlearn_db`
3. **Configure:** Update `application.properties` with your credentials
4. **Run:** `mvn spring-boot:run`

## 📚 Main Endpoints
- `GET /api/quizzes` - List all quizzes
- `POST /api/quizzes` - Create new quiz
- `GET /api/exercises/{quizId}` - Get quiz exercises
- `POST /api/images/search` - Search images via Google API

## 👤 Author
**Anis Saidi** - [GitHub](https://github.com/aniiiisss123)

