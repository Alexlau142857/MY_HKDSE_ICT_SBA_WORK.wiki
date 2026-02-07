# Welcome to the MY_HKDSE_ICT_SBA_WORK wiki!

# Project Summary: C++ Login System

This project is a text-based program made with **C++20**. It provides a safe login system that helps manage user accounts and admin settings.

---

## How Data is Saved (Storage Structure)

> **⚠️ Note:** This project is in the early stages. For now, data is saved in a simple **TXT file (`account.txt`)**.
> In the future, we will use a real **Database System (SQL/NoSQL)**.

* **Current Storage Way:** `UserID Password` (Separated by a space).
* **How it works:** The program reads data into the memory when it starts and saves it back to the file if anything changes.

---

## Feature List

### 1. Managing User Accounts

Basic functions for creating and using accounts.

* **Sign up (Registration)**
* [x] **Create Account**: Users can create a new account with an ID. `✅ Finished`
* [x] **Checking Inputs**: Checks if the ID is empty or has spaces. `✅ Finished`
* [x] **Password Check**: Makes sure the password is 8-16 characters long and has big letters, small letters, and numbers. `✅ Finished`
* **Logging in (Authentication)**
* [x] **Checking Login Info**: Checks if the User ID and Password are correct. `✅ Finished`
* [x] **Hiding Passwords**: Shows `*` when you type your password. You can press **Tab** to show or hide it. `✅ Finished`
* **Log out**
* [x] **Exit Session**: Clears the current user data and goes back to the main menu. `✅ Finished`
* **User Profile**
* [x] **Change Password**: Logged-in users can update their passwords. `✅ Finished`
* [ ] **Update ID**: Let users change their ID. `📝 ToDo`

### 2. Safety Features (Security)

* **Permissions (Access Control)**
* [x] **User Roles**: The program knows the difference between **Normal Users** and **Admins**. `✅ Finished`
* [x] **Admin Tools**:
* See all accounts.
* Add accounts from a file.
* Save accounts to a file.
* Delete a user. `✅ Finished`
* **Stopping Hackers**
* [x] **Login Limits**: If someone fails to log in 5 times in a row, the account is locked for 30 seconds. `✅ Finished`
* **Data Safety**
* [ ] **Get Password Back**: Reset passwords using an email link. `📝 ToDo`

### 3. Extra Features (Optional)

Planned features for the future.

* [ ] **Activity Records**: Keep track of login times and device info. `📝 ToDo`

---

## How to Build & Run

This project uses **C++20** features.

1. **Turn the code into a program (Compile):**

```bash
g++ main.cpp -std=c++20 -o app

```

2. **Run the program:**

* **Windows:** `app.exe`
* **Linux/macOS:** `./app`

---
