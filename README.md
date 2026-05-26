# PetsHUB
> A full-stack pet adoption and food management platform with separate Admin and User roles, built using Java JSP/Servlets and MySQL.

-----

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Team](#team)

-----

## 📖 About

Pet Hub is a full-stack web application designed to streamline pet adoption. Users can browse available pets and submit adoption requests, while admins manage listings and approve or reject applications. The platform is fully responsive and supports **100+ concurrent users**.

-----

## ✨ Features

### 👤 User

- Secure registration and login
- Browse available pets with details
- Submit adoption requests
- Track request status

### 🛠️ Admin

- Manage pet listings (Add, Edit, Remove)
- Review and approve/reject adoption requests
- Manage user submissions

### 🔧 General

- Responsive design across all devices
- Secure session management
- Version controlled with Git/GitHub
- Deployed on cloud platform

-----

## 🛠️ Tech Stack

|Layer          |Technology             |
|---------------|-----------------------|
|Backend        |Java, JSP, Servlets    |
|Frontend       |HTML5, CSS3, JavaScript|
|Database       |MySQL                  |
|Server         |Apache Tomcat          |
|Version Control|Git & GitHub           |

-----

## 🚀 Getting Started

### Prerequisites

- Java 8+
- Apache Tomcat 9+
- MySQL 8+
- Eclipse IDE / IntelliJ IDEA

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/manu072093/pet-hub.git

# 2. Import the project into your IDE as a Dynamic Web Project

# 3. Set up the database
# Open MySQL and run:
CREATE DATABASE pethub_db;
# Then import the provided SQL dump file

# 4. Configure DB connection
# Update db credentials in your DBConnection utility class:
# url = "jdbc:mysql://localhost:3306/pethub_db"
# username = "YOUR_USERNAME"
# password = "YOUR_PASSWORD"

# 5. Deploy on Apache Tomcat
# Add the project to Tomcat server in your IDE and Start
```

> App runs at: `http://localhost:8080/pet-hub`

-----

## 📁 Project Structure

```
pet-hub/
├── src/
│   └── com/pethub/
│       ├── servlet/         # Servlet Controllers
│       ├── dao/             # Database Access Objects
│       ├── model/           # Java Bean Classes
│       └── util/            # DB Connection Utility
├── WebContent/
│   ├── WEB-INF/
│   │   └── web.xml          # Servlet Configuration
│   ├── pages/               # JSP Pages
│   ├── css/                 # Stylesheets
│   ├── js/                  # JavaScript files
│   └── images/              # Static assets
```

-----

## 📸 Screenshots

> *Add screenshots of your app here*

-----

## 👥 Team

|Name             |Role              |
|-----------------|------------------|
|Manoj Kumar M    |Backend & Database|
|*(Teammate Name)*|Frontend & UI     |

-----

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

-----

<p align="center">Made with ❤️ by <a href="https://github.com/manu072093">Manoj Kumar M</a></p>
