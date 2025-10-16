# Ambanasi - Web Donation Platform

Ambanasi is a full-stack web application for managing and facilitating donations, built with Java (Spring Boot) for the backend and HTML/CSS for the frontend. The platform features role-based access control with separate interfaces and functionalities for Administrators, Foundations (Yayasan), and Donors (Donatur).

---

## ✨ Features

This application provides a tailored experience for three distinct user roles:

### 👤 Admin Role
Admins have full oversight and control over the platform through a dedicated dashboard.
- **Dashboard Analytics**: View key statistics in real-time, including total campaigns, total donations raised, and the number of active vs. completed campaigns.
- **User Management**: Access a complete list of all users (Donors and Foundations) with the ability to delete accounts.
- **Campaign Oversight**: View and manage all donation campaigns on the platform, including the ability to delete them.
- **Foundation Registration**: Onboard new foundations by creating their accounts directly from the admin panel.

### 🏛️ Foundation (Yayasan) Role
Foundations can manage their fundraising efforts through a personalized portal.
- **Dedicated Dashboard**: Log in to a dashboard to view and manage their own campaigns.
- **Campaign Creation**: Easily create new donation campaigns by providing a title, description, and fundraising target.
- **Progress Tracking**: Monitor the amount of funds raised for each of their campaigns.

### ❤️ Donor (Donatur) Role
Donors have a seamless experience to discover and contribute to causes they care about.
- **Account Management**: Register for a new account and log in to a personal dashboard.
- **Browse Campaigns**: View and explore a list of all active donation campaigns.
- **Make a Donation**: Securely donate to a campaign of their choice.
- **Donation History**: Track and view a personal history of all past donations.

---

## 🛠️ Technologies Used

- **Backend**: Java, Spring Boot (Spring Web, Spring Data JPA, Spring Security)
- **Database**: MySQL
- **Frontend**: HTML, CSS, Thymeleaf
- **Build Tool**: Maven

---

## 🚀 Setup and Installation Guide

Follow these steps to run the project locally.

### 1. Prerequisites
Make sure you have the following software installed on your machine:
- Java Development Kit (JDK) 17 or higher.
- Apache Maven.
- XAMPP (or any other local server with MySQL).

### 2. Database Setup
1.  **Start XAMPP**: Open the XAMPP Control Panel and start the **Apache** and **MySQL** modules.
2.  **Open phpMyAdmin**: In your browser, navigate to `http://localhost/phpmyadmin`.
3.  **Create Database**: Click **"New"** on the left sidebar, enter a database name (e.g., `donasi_db`), and click **"Create"**.
4.  **Import Data**: Select the newly created database, click the **"Import"** tab, choose the `donasi.sql` file from this project, and click **"Go"**. This will set up all required tables.


### 3. Application Configuration
- Open the `application.properties` file located in `src/main/resources`.
- Verify that the database URL, username, and password match your local MySQL setup:
    ```properties
    spring.datasource.url=jdbc:mysql://localhost:3306/donasi_db
    spring.datasource.username=root
    spring.datasource.password=
    ```

### 4. Run the Application
1.  **Open the Project**: Open the project folder in your preferred IDE (e.g., VS Code, IntelliJ IDEA).
2.  **Build the Project**: Your IDE should automatically detect the `pom.xml` file and install all necessary dependencies.
3.  **Run from Terminal**: Open a terminal in the root directory of the project and run:
    ```bash
    ./mvnw spring-boot:run
    ```
4.  Wait for the terminal to indicate that the application has started on port `8080`.

---

## 🌐 Usage

1.  **Access the Login Page**: Open your browser and navigate to **`http://localhost:8080/donasi/login`**.
2.  **Register/Login**:
    - If you are a new donor, create an account.
    - Log in as a **Donor**, **Foundation**, or **Admin** to be redirected to the appropriate dashboard.
3.  **Explore**: Navigate through the website's features based on your user role.

---
