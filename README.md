# 🔐 Laravel Authentication System

A simple and secure Authentication System built using Laravel. This project allows users to register, login, manage their profile, and update personal details including profile image.

---

## 🚀 Features

* ✅ User Registration
* ✅ User Login & Logout
* ✅ Session Management
* ✅ Profile View
* ✅ Edit Profile

  * Update Name
  * Update Email
  * Update Password
  * Confirm Password Validation
  * Upload Profile Image
* ✅ Secure Password Hashing
* ✅ Form Validation

---

## 🛠️ Tech Stack

* **Backend:** Laravel (PHP)
* **Frontend:** Blade Templates, Bootstrap
* **Database:** MySQL
* **Authentication:** Laravel Built-in Auth + Session

---

## 📸 Project Flow

1. User registers with name, email, and password
2. User logs into the system
3. Session is created for authenticated user
4. User can view profile
5. User can edit:

   * Name
   * Email
   * Password (optional)
   * Profile Image
6. Changes are saved and reflected instantly

---

## 📂 Installation

Follow these steps to run the project locally:

```bash
# Clone the repository
git clone https://github.com/coolprasad15/laravel_auth.git

# Go to project folder
cd laravel_auth

# Install dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate app key
php artisan key:generate

# Configure database in .env

# Run migrations
php artisan migrate

# Start the server
php artisan serve
```

---

### 5. Configure database

Update `.env` file with your database credentials:

```
DB_DATABASE=authentication
DB_USERNAME=root
DB_PASSWORD=
```
---

## 🔐 Validation Rules

* Name: Required
* Email: Required & Valid
* Password: Optional (min 6, confirmed)
* Image: JPG, JPEG

---

## 📁 Folder Structure (Important)

* `app/Http/Controllers` → Handles logic
* `resources/views` → Blade templates
* `routes/web.php` → Application routes
* `public/uploads` → Profile images

---

## 💡 Key Concepts Used

* Laravel Authentication
* Middleware
* Form Validation
* File Upload Handling
* Session Handling
* Blade Templating

---

## 📌 Future Improvements

* Add Email Verification
* Add Password Reset
* Add API Authentication (JWT / Sanctum)
* Improve UI/UX

---

## 👨‍💻 Author

**Prasad Guhagarkar**

---
