# 🔐 Password Manager

A simple command-line **Password Manager** built with Python and `cryptography.fernet`.  
It allows you to securely create, store, and retrieve passwords using encryption.

---

## ✨ Features
- Generate a new encryption key
- Load an existing key
- Create a new encrypted password file
- Load an existing password file
- Add new passwords securely
- Retrieve stored passwords

---

## 🛠️ Requirements
- Python 3.7+
- [`cryptography`](https://pypi.org/project/cryptography/)

Install dependencies:
```bash
pip install cryptography
```

---

## 🚀 Usage

Run the program:
```bash
python password_manager.py
```

You will see the menu:
```
What do you want to do?
(1) Create a new key
(2) Load an existing key
(3) Create a new password file
(4) Load an existing password file
(5) Add a new password
(6) Get a password
(q) Quit
```

### Example workflow:
1. Create a new key:
   ```
   Enter path: key.key
   ```
2. Create a new password file:
   ```
   Enter path: passwords.txt
   ```
3. Add a new password:
   ```
   Enter site: github
   Enter password: mySecret123
   ```
4. Retrieve a password:
   ```
   What site do you want: github
   Password for github is mySecret123
   ```

---

## 📂 Project Structure
```
password_manager.py   # main script
README.md             # project documentation
```

---

## ⚠️ Note
- Keep your **key file** safe. Without it, you cannot decrypt your saved passwords.
- This project is for **educational purposes** only. Do not use it for sensitive/real-world password management.
