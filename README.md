<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=180&section=header&text=Banking%20Portal&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Secure%20Full-Stack%20Online%20Banking%20Application&descAlignY=60&descSize=18" alt="Banking Portal banner" width="100%"/>

<br/>

<img src="./BankingPortal-UI/src/assets/dashboard.png" alt="Banking Portal – Dashboard" width="92%"/>

<br/><br/>

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-18-DD0031?style=flat-square&logo=angular&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [How It Works](#-how-it-works)
- [API Reference](#-api-reference)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

**Banking Portal** is a full-stack web application that lets customers manage their money online. Users can register, secure their account with a PIN, deposit and withdraw cash, transfer funds, and track their spending through an interactive dashboard.

The application is split into two independent projects:

| Project | Description |
|---|---|
| **`BankingPortal-API`** | RESTful backend built with Spring Boot, Spring Security and JWT |
| **`BankingPortal-UI`** | Responsive single-page frontend built with Angular and Tailwind CSS |

---

## ✨ Key Features

- 🔐 **Secure authentication** with JWT and Spring Security
- 📧 **Email OTP verification** and password reset
- 🔢 **Account PIN** creation and update to authorise transactions
- 💰 **Deposit and withdraw** cash
- 🔁 **Fund transfer** between accounts with balance validation
- 🛡️ **Idempotency and OTP retry limits** to prevent duplicate and abusive requests
- 📜 **Transaction history** with Excel export and email statement
- 📊 **Dashboard analytics** with daily, monthly, pie and line charts
- 🌍 **IP geolocation** lookup
- 📘 **Swagger / OpenAPI** interactive documentation

---

## 🛠️ Tech Stack

### 🎨 Frontend

<p align="left">
  <a href="https://angular.dev"><img src="https://skillicons.dev/icons?i=angular,ts,tailwind,html,css,nodejs,npm&perline=7" alt="Angular, TypeScript, Tailwind CSS, HTML, CSS, Node.js, npm"/></a>
</p>

<p align="left">
  <img src="https://img.shields.io/badge/RxJS-B7178C?style=for-the-badge&logo=reactivex&logoColor=white" alt="RxJS"/>
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js"/>
  <img src="https://img.shields.io/badge/SheetJS-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="SheetJS"/>
  <img src="https://img.shields.io/badge/Jasmine-8A4182?style=for-the-badge&logo=jasmine&logoColor=white" alt="Jasmine"/>
  <img src="https://img.shields.io/badge/Karma-56C5A8?style=for-the-badge&logo=karma&logoColor=white" alt="Karma"/>
</p>

### ⚙️ Backend

<p align="left">
  <a href="https://spring.io/projects/spring-boot"><img src="https://skillicons.dev/icons?i=java,spring,hibernate,mysql,redis,maven,gmail&perline=7" alt="Java, Spring Boot, Hibernate, MySQL, Redis, Maven, Gmail"/></a>
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring Security"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
  <img src="https://img.shields.io/badge/Caffeine%20Cache-FF6F00?style=for-the-badge&logo=spring&logoColor=white" alt="Caffeine Cache"/>
  <img src="https://img.shields.io/badge/MapStruct-E4572E?style=for-the-badge&logoColor=white" alt="MapStruct"/>
  <img src="https://img.shields.io/badge/Lombok-CA0C1B?style=for-the-badge&logoColor=white" alt="Lombok"/>
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="Swagger"/>
  <img src="https://img.shields.io/badge/JUnit%205-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit 5"/>
</p>

### 🐳 DevOps and Tools

<p align="left">
  <a href="https://www.docker.com"><img src="https://skillicons.dev/icons?i=docker,git,github,postman&perline=4" alt="Docker, Git, GitHub, Postman"/></a>
</p>

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[🖥️ Angular UI<br/>localhost:4200] -- "HTTP + JWT" --> B[⚙️ Spring Boot REST API<br/>localhost:8180]
    B --> C[(🗄️ MySQL<br/>users, accounts, transactions)]
    B --> D[(⚡ Redis / Caffeine<br/>OTP and cache)]
    B --> E[📧 SMTP<br/>OTP and statement emails]
    B --> F[🌍 IP Geolocation API]
```

---

## 🔄 How It Works

| Step | What happens |
|:---:|---|
| **1** | **Register / Login.** The user signs up through the Angular form. The API validates the data, hashes the password, and creates the user and bank account in MySQL. On login the API returns a **JWT**. |
| **2** | **Token handling.** The Angular `auth.interceptor` attaches `Authorization: Bearer <token>` to every request. On the server, `JwtAuthenticationFilter` validates it before the request reaches a controller. Route guards keep logged-out users away from private pages. |
| **3** | **PIN setup.** A new user creates an account PIN, which is required for deposits, withdrawals and transfers. |
| **4** | **OTP verification.** OTPs are emailed through SMTP and stored in Redis/cache. Retry attempts are counted, and too many failures are blocked. The same flow powers password reset. |
| **5** | **Transactions.** Deposit, withdraw and transfer requests are validated (amount, balance, PIN) and saved as `Transaction` records. An idempotency cache prevents duplicate submissions. |
| **6** | **Dashboard.** The API returns user and account data, and the UI draws it as daily, monthly, pie and line charts with Chart.js. |
| **7** | **History and export.** Users can browse past transactions, download them as Excel, or have a statement emailed. |

---

## 📡 API Reference

Interactive documentation is available at **http://localhost:8180/swagger-ui/index.html** once the backend is running.

<details>
<summary><b>👤 Users</b> — <code>/api/users</code></summary>

| Method | Endpoint | Description |
|:---:|---|---|
| `POST` | `/api/users/register` | Register a new user |
| `POST` | `/api/users/login` | Login and receive a JWT |
| `POST` | `/api/users/generate-otp` | Send an OTP to the user's email |
| `POST` | `/api/users/verify-otp` | Verify an OTP |
| `POST` | `/api/users/update` | Update the user profile |
| `GET` | `/api/users/logout` | Logout |

</details>

<details>
<summary><b>💳 Account</b> — <code>/api/account</code></summary>

| Method | Endpoint | Description |
|:---:|---|---|
| `GET` | `/api/account/pin/check` | Check whether a PIN exists |
| `POST` | `/api/account/pin/create` | Create a PIN |
| `POST` | `/api/account/pin/update` | Update the PIN |
| `POST` | `/api/account/deposit` | Deposit cash |
| `POST` | `/api/account/withdraw` | Withdraw cash |
| `POST` | `/api/account/fund-transfer` | Transfer funds to another account |
| `GET` | `/api/account/transactions` | Get transaction history |
| `GET` | `/api/account/send-statement` | Email the statement |

</details>

<details>
<summary><b>📊 Dashboard</b> — <code>/api/dashboard</code></summary>

| Method | Endpoint | Description |
|:---:|---|---|
| `GET` | `/api/dashboard/user` | Get user details |
| `GET` | `/api/dashboard/account` | Get account details |

</details>

<details>
<summary><b>🔑 Password Reset</b> — <code>/api/auth</code></summary>

| Method | Endpoint | Description |
|:---:|---|---|
| `POST` | `/api/auth/password-reset/send-otp` | Send a reset OTP |
| `POST` | `/api/auth/password-reset/verify-otp` | Verify the reset OTP |
| `POST` | `/api/auth/password-reset` | Set a new password |

</details>

---

## 🚀 Getting Started

### Prerequisites

| Tool | Version | Verify with |
|---|:---:|---|
| Java JDK | 17+ | `java -version` |
| Maven | 3.8+ (or use the bundled `mvnw`) | `mvn -v` |
| Node.js | 18+ | `node -v` |
| Angular CLI | 18 | `ng version` |
| Docker Desktop | latest | `docker -v` |
| Git | latest | `git --version` |

```bash
# Install the Angular CLI if you don't have it
npm install -g @angular/cli@18
```

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Start MySQL and Redis

```bash
cd BankingPortal-API/docker
docker compose up -d
```

This starts **MySQL 8** on port `3306` and **Redis 7** on port `6379`.

### 3. Configure the backend

Edit `BankingPortal-API/src/main/resources/application.properties`:

```properties
server.port=8180

# Database
spring.datasource.url=jdbc:mysql://localhost:3306/bankingportal?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=<your-mysql-password>      # "root" if you used the Docker Compose file

# JWT (use a long random string, 64+ characters)
jwt.secret=<your-long-random-secret>
jwt.expiration=86400000

# Email (Gmail example – use an App Password)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=<your-email@gmail.com>
spring.mail.password=<your-gmail-app-password>

# Geolocation (optional)
geo.api.url=https://api.findip.net/
geo.api.key=<your-api-key>
```

> ⚠️ **Never commit real passwords or secrets.** Use environment variables instead, such as `SPRING_DATASOURCE_PASSWORD`, `SPRING_MAIL_PASSWORD` and `JWT_SECRET`.
>
> 💡 **Gmail App Password:** Google Account → Security → enable 2-Step Verification → App passwords.

### 3b. Run the backend

```bash
cd BankingPortal-API
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
```

API: **http://localhost:8180** · Swagger: **http://localhost:8180/swagger-ui/index.html**

### 4. Run the frontend

```bash
cd BankingPortal-UI
npm install
ng serve
```

Open **http://localhost:4200** 🎉

> The UI calls the API at `http://localhost:8180/api`. To change it, edit `apiUrl` in `BankingPortal-UI/src/environment/`.

### 5. Run the tests (optional)

```bash
cd BankingPortal-API && ./mvnw test      # backend
cd BankingPortal-UI  && ng test          # frontend
```

---

## 📁 Project Structure

```
.
├── BankingPortal-API/
│   ├── docker/                    # docker-compose (MySQL + Redis)
│   ├── src/main/java/com/webapp/bankingportal/
│   │   ├── config/                # Security, CORS, Redis, Cache, Swagger
│   │   ├── controller/            # REST controllers
│   │   ├── service/               # Business logic
│   │   ├── repository/            # Spring Data JPA repositories
│   │   ├── entity/                # Database entities
│   │   ├── dto/                   # Request / response objects
│   │   ├── mapper/                # MapStruct mappers
│   │   ├── security/              # JWT filter and entry point
│   │   ├── exception/             # Custom exceptions
│   │   └── util/                  # Helpers and validation
│   ├── src/test/                  # JUnit tests
│   └── pom.xml
│
└── BankingPortal-UI/
    ├── src/app/
    │   ├── components/            # Login, dashboard, deposit, transfer, charts ...
    │   ├── services/              # API and auth services
    │   ├── guards/                # Route guards
    │   └── auth.interceptor.ts    # Adds the JWT to requests
    ├── src/environment/           # API URL configuration
    └── package.json
```

---

## 🧰 Troubleshooting

| Problem | Solution |
|---|---|
| `Access denied for user 'root'` | The MySQL password in `application.properties` does not match your database. |
| `RedisConnectionFailureException` | Redis is not running. Run `docker compose up -d` again. |
| OTP email not arriving | Use a Gmail **App Password** and check the spam folder. |
| CORS error in the browser | Make sure the UI runs on `http://localhost:4200`. |
| Port already in use | Change `server.port` (backend) or run `ng serve --port 4300` (frontend). |
| Docker image fails with Java errors | The project needs **Java 17**. Use `eclipse-temurin:17` as the base image in the `Dockerfile`. |

---

## 🗺️ Roadmap

- [ ] Pagination in the transaction table
- [ ] Dashboard chart UI improvements
- [ ] Store JWT in the database and remove it on logout
- [ ] Email notification on account login
- [x] Email bank statement

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

<div align="center">

**Made with ❤️ using Spring Boot and Angular**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2a5298,100:1e3c72&height=100&section=footer" width="100%" alt="footer"/>

</div>
