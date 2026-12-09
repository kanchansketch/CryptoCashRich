<div align="center">
 
# 💰 CryptoCashRich
 
### Secure REST API for live cryptocurrency prices with JWT authentication
 
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?logo=springboot&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![CoinMarketCap](https://img.shields.io/badge/Data-CoinMarketCap-17181B)
![Postman](https://img.shields.io/badge/Postman-Collection-FF6C37?logo=postman&logoColor=white)
 
[About](#-about) • [Features](#-features) • [Tech stack](#-tech-stack) • [Getting started](#-getting-started) • [API](#-api-reference) • [Screenshots](#-screenshots)
 
</div>
 
---
 
## 📖 About
 
CryptoCashRich is a Spring Boot backend where users sign up, log in and receive a **JWT token**. With that token they can look up the latest prices of one or more cryptocurrencies (for example `BTC`, `ETH`, `LTC`). Prices come from the **CoinMarketCap** API, and every lookup is saved in MySQL.
 
The project was built as an assignment, and it focuses on secure authentication, validation, rate limiting and clean API design.
 
---
 
## ✨ Features
 
- 📝 **User signup and login** with BCrypt-hashed passwords
- 🔑 **JWT authentication:** tokens are signed with HS512 and valid for 5 hours
- 🛡️ **Protected endpoints:** everything except signup and login needs a valid token
- 💹 **Live crypto prices:** search several symbols in one call through the CoinMarketCap API
- 🗄️ **Price history storage:** each result is saved with symbol, name, price, timestamp and the user who asked
- 🚦 **Rate limiting:** a configurable limit per time window, returning `429 Too Many Requests`
- ✅ **Input validation** with Hibernate Validator and centralized error responses
- 👤 **Profile update** endpoint
- 📬 **Postman collection** included for quick testing
 
---
 
## 🧰 Tech stack
 
| Layer | Technology |
|-------|-----------|
| Language | Java 17 |
| Framework | Spring Boot 3.2.5 (Web, Security, Data JPA) |
| Auth | Spring Security + JJWT 0.11.2 |
| Database | MySQL (via Spring Data JPA / Hibernate) |
| Validation | Hibernate Validator |
| External API | CoinMarketCap Pro API (`quotes/latest`) |
| Build | Maven (wrapper included) |
 
---
 
## 📁 Project structure
 
```
CryptoCashRich/
├── src/main/java/in/reinventing/cashrich/
│   ├── controller/       # UserAuthenticationController, CryptocurrencyController
│   ├── service/          # User, Cryptocurrency and JWT user-details services
│   ├── repository/       # UserRepository, CryptocurrencyDataRepository
│   ├── entities/         # User, CryptocurrencyData
│   ├── dtos/             # Login, JWT, User and response DTOs
│   ├── securityconfig/   # SecurityConfig, JwtRequestFilter, JwtTokenUtil, RateLimiter
│   └── exception/        # Custom exceptions
├── src/main/resources/application.properties
├── CryptoAPI.postman_collection.json
└── pom.xml
```
 
---
 
## 🚀 Getting started
 
### Prerequisites
- Java 17
- MySQL 8+
- A CoinMarketCap API key ([get a free one](https://coinmarketcap.com/api/))
 
### 1. Clone
```bash
git clone https://github.com/kanchansketch/CryptoCashRich.git
cd CryptoCashRich
```
 
### 2. Create the database
```sql
CREATE DATABASE crypto_db;
```
Tables are created automatically on first run.
 
### 3. Configure `src/main/resources/application.properties`
Use your own values, and prefer environment variables over committing credentials.
 
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/crypto_db
spring.datasource.username=<db-user>
spring.datasource.password=<db-password>
 
coinmarketcap.api.key=<your-coinmarketcap-key>
 
# Rate limiter: max requests per interval (milliseconds)
rateLimit.intervalInMillis=60000
rateLimit.maxRequestsPerInterval=100
```
 
### 4. Run
```bash
./mvnw spring-boot:run
```
The API starts on **http://localhost:8080**.
 
---
 
## 🔌 API reference
 
| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| `POST` | `/api/users/signup` | ❌ | Register a new user |
| `POST` | `/api/users/login` | ❌ | Log in and receive a JWT |
| `POST` | `/api/users/update` | ✅ | Update the user profile |
| `GET` | `/api/cryptocurrency/search?symbols=BTC,ETH,LTC` | ✅ | Get latest prices for the given symbols |
 
### Example flow
 
**1. Sign up**
```http
POST /api/users/signup
Content-Type: application/json
 
{
  "username": "johndoe",
  "password": "StrongPass123",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "mobile": "9999999999"
}
```
 
**2. Log in**
```http
POST /api/users/login
Content-Type: application/json
 
{ "username": "johndoe", "password": "StrongPass123" }
```
The response contains a `jwttoken`.
 
**3. Search prices**
```http
GET /api/cryptocurrency/search?symbols=BTC,ETH
Authorization: Bearer <jwttoken>
```
 
### Status codes
 
| Code | Meaning |
|------|---------|
| `200` | Success |
| `401` | Missing, invalid or expired token |
| `429` | Rate limit exceeded |
 
The ready-made [Postman collection](CryptoAPI.postman_collection.json) covers signup, login, update and search. Import it into Postman to try the flow.
 
---
 
## 🖼 Screenshots
 
> Add your images to `docs/screenshots/` and they will show here.
 
| Signup | Login (JWT) |
|:---:|:---:|
| <img src="docs/screenshots/signup.png" width="400"/> | <img src="docs/screenshots/login.png" width="400"/> |
| **Crypto search** | **Rate limit (429)** |
| <img src="docs/screenshots/search.png" width="400"/> | <img src="docs/screenshots/rate-limit.png" width="400"/> |
 
---
 
## 🗺 Roadmap
 
- [ ] Endpoint to view a user's saved price history
- [ ] Docker and docker-compose setup
- [ ] Swagger / OpenAPI documentation
- [ ] Unit and integration tests
- [ ] Caching of CoinMarketCap responses
 
---
 
## 🤝 Contributing
 
1. Fork the repo
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit and push your changes
4. Open a Pull Request
 
---
 
## 👤 Author
 
**Kanchan**: [@kanchansketch](https://github.com/kanchansketch)
 
---
 
<div align="center">
 
⭐ Star this repo if you find it useful!
 
</div>
 
