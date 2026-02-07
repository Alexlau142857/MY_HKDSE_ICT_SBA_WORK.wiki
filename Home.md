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
