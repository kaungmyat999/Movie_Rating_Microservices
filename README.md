# 🎬 Spring Boot Microservices — Movie Rating Application

This project showcases a microservices-based backend architecture for a simple movie-rating application similar to IMDB. Each microservice runs independently and communicates via REST using Eureka for service discovery.

---

## 🚀 Technologies Used
- **Spring Boot**
- **Spring Cloud Eureka** – Service discovery & registration  
- **Spring Cloud Hystrix** – Circuit Breaker, Dashboard, Bulkhead pattern  
- **REST APIs**

---

## 🧩 Service Overview

### **MovieInfoService**
- Retrieves movie information.  
- Integrates with **TheMovieDB API** for external movie metadata.

### **RatingsDataService**
- Provides user-specific movie ratings.  
- Acts as the backend source for all rating data.

### **MovieCatalogService**
- Aggregates movie details and rating data from both services.  
- Returns a combined movie catalog for each user.

### **DiscoveryServer (Eureka Server)**
- Central service registry used by all microservices.  
- Enables dynamic lookup instead of hard-coding service URLs.

---

## ▶️ Running the Application

Start with the **DiscoveryServer**, then run each remaining service using an IDE or:

```bash
mvn spring-boot:run
```
---

##📍 Available Endpoints

Service	Endpoint
Discovery Server	http://localhost:8761

Movie Catalog Service	http://localhost:8081/catalog/{userId}

Movie Info Service	http://localhost:8082/movies/{movieId}

Ratings Data Service	http://localhost:8083/ratings/{userId}

Hystrix Dashboard	http://localhost:8081/hystrix