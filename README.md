# TrackIt 📍

### Share Memories. Discover Places. Connect Through Experiences.

TrackIt is a location-based social media mobile application that allows users to capture, share, and discover personal memories connected to real-world locations.

Users can share memories in the form of photos, videos, or text, enriched with titles, descriptions, dates, and geographical locations. These memories appear on an interactive map, allowing others to explore experiences and stories associated with nearby places.

TrackIt combines social networking, location-based discovery, and real-time communication to create a more meaningful way of sharing experiences.

## ✨ Key Features

- **User Authentication:** Secure registration and login using JWT authentication.
- **Memory Management:** Create, edit, and delete memories containing photos, videos, and text.
- **Interactive Map:** Explore memories based on geographical locations.
- **Social Interactions:** Like, unlike, comment, and reply to memories.
- **Bookmarks:** Save interesting memories for later.
- **Follow System:** Follow and unfollow users and explore their content.
- **Privacy Controls:** Set memories as public or private.
- **Real-Time Chat:** Communicate directly with other users through real-time messaging.
- **Push Notifications:** Receive notifications about likes, comments, follows, and other interactions.
- **Memory Statistics:** Track views, likes, and comments.
- **Content Reporting:** Report inappropriate content for moderation.

## 🛠️ Tech Stack

### Mobile Application
- React Native
- TypeScript
- Redux Toolkit
- Redux Toolkit Query
- React Navigation
- React Native Maps

### Backend
- Node.js
- Fastify
- TypeScript
- PostgreSQL
- Prisma ORM
- JWT Authentication
- Socket.IO / WebSockets

### Cloud & External Services
- Firebase Cloud Messaging (FCM)
- Cloudinary
- Google Maps API

### Architecture & Development
- Clean Architecture
- RESTful APIs
- Git & GitHub
- Postman

## 🏗️ Architecture

The backend follows **Clean Architecture** principles to ensure separation of concerns, maintainability, and scalability.

The project is organized into four main layers:

- **Domain Layer:** Contains core business entities, repository interfaces, and value objects.
- **Application Layer:** Handles business logic, use cases, DTOs, and validation.
- **Infrastructure Layer:** Manages database access, repository implementations, and external service integrations.
- **Interface Layer:** Handles controllers, routes, and middleware.

This architecture helps keep business logic independent of external frameworks and infrastructure.

## 📱 Application Overview

TrackIt provides a mobile-first experience designed for both Android and iOS users.

The application includes:
- Interactive map for discovering location-based memories.
- Personalized user profiles.
- Memory feeds and detailed memory views.
- Social interaction and messaging features.
- Push notifications to keep users updated.


## 👩‍💻 Development Team

**TrackIt** was developed as a graduation project at Al-Balqa Applied University, Jordan (2025).

- Leen Alnimer
- Khattab Fayyad

**Supervisor:** Dr. Dheeb Al-Bashish

---

*TrackIt — Every memory has a place.* 📍
