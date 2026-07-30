# 📒 Contact Book Management System

A secure **Contact Book Management System** built with **Python, MySQL, and Object-Oriented Programming (OOP)**. This application allows users to register, log in securely using encrypted passwords, and manage their personal contacts through a simple command-line interface.

---

# 🚀 Features

* 👤 User Registration
* 🔐 Secure Login using **bcrypt password hashing**
* ➕ Add new contacts
* 📋 View all contacts
* 🔍 Search contacts by name, phone number, or email
* 🗑 Delete contacts
* 💾 Data stored permanently in MySQL
* 🛡 Passwords are securely encrypted before storage

---

# 🛠 Technologies Used

* Python 3
* MySQL
* mysql-connector-python
* bcrypt
* Object-Oriented Programming (OOP)

---

# 📚 OOP Concepts Implemented

This project demonstrates the four fundamental pillars of Object-Oriented Programming.

### Encapsulation

* User ID is stored as a private attribute (`__current_user_id`).
* Access to user information is controlled through methods.

### Abstraction

* The `Database` class hides database connection and query execution details.
* Other classes interact with the database using simple methods like `execute()` and `fetch()`.

### Inheritance

* `User` inherits from `Database`.
* `ContactBook` inherits from `User`.
* `AdvancedContactBook` inherits from `ContactBook`.

### Polymorphism

* The `display_contact()` method is implemented in `AdvancedContactBook` to provide a customized way of displaying contact information.

---

# 📂 Project Structure

```
Contact-Book/
│
├── main.py
├── README.md
└── requirements.txt
```

---

# 🗄 Database Schema

## Users Table

| Column   | Type                              |
| -------- | --------------------------------- |
| id       | INT (Primary Key, Auto Increment) |
| username | VARCHAR(100) UNIQUE               |
| password | VARCHAR(255)                      |

## Contacts Table

| Column  | Type                              |
| ------- | --------------------------------- |
| id      | INT (Primary Key, Auto Increment) |
| user_id | INT (Foreign Key)                 |
| name    | VARCHAR(100)                      |
| phone   | VARCHAR(20)                       |
| email   | VARCHAR(100)                      |

---

# ⚙ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/contact-book.git
```

### 2. Move into the project folder

```bash
cd contact-book
```

### 3. Install dependencies

```bash
pip install mysql-connector-python bcrypt
```

### 4. Create the MySQL database

```sql
CREATE DATABASE contact_book;
```

### 5. Create the required tables

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE contacts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    name VARCHAR(100),
    phone VARCHAR(20),
    email VARCHAR(100),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 6. Update database credentials

Modify the following section in `main.py` according to your MySQL configuration:

```python
host="localhost"
user="root"
password="your_password"
database="contact_book"
```

### 7. Run the application

```bash
python main.py
```

---

# 💻 Sample Menu

```
1. Register
2. Login
3. Exit

After Login

1. Add Contact
2. View Contacts
3. Search Contact
4. Delete Contact
5. Logout
```

---

# 📸 Output

You can add screenshots of the application here after uploading them to your repository.

Example:

```
images/home.png
images/login.png
images/contacts.png
```

Then display them in the README:

```markdown
![Home](images/home.png)
```

---

# 🔒 Security

* Passwords are never stored in plain text.
* Passwords are encrypted using the **bcrypt** hashing algorithm.
* Each user can access only their own contacts.

---

# 🎯 Future Improvements

* Update/Edit contact information
* Contact categories (Family, Friends, Work)
* Export contacts to CSV or Excel
* Import contacts from CSV
* Email validation
* Phone number validation
* Graphical User Interface (Tkinter or PyQt)
* REST API using Flask or FastAPI

---

# 👨‍💻 Author

**Krishnakumar Bihari**

If you found this project useful, consider giving it a ⭐ on GitHub.
