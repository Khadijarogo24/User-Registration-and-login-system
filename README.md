# User-Registration-and-login-system
**User Registration and Login System** is a simple Python project that lets users securely register and log in. It demonstrates authentication using password hashing, input validation, and file handling, with both a command-line version and a Streamlit web app for easy and interactive user management.

#  User Registration and Login System

A simple yet secure **User Registration and Login System** built using **Python**.
This project demonstrates two interfaces:

1. **Command-Line Interface (CLI)** — implemented in `main.ipynb`
2. **Streamlit Web App** — implemented in `app.py` (or `streamlit_app.py`)

Both versions allow users to **register**, **login**, and **validate credentials** securely, while demonstrating password hashing, input validation, and basic file handling.

---

##  Project Structure

```
├── main.ipynb                # Console-based Python version
├── streamlit_app.py          # Streamlit web interface
├── users.txt                 # Stores registered user credentials
├── README.md                 # Project documentation
```

---

##  Features

###  Console Version (`main.ipynb`)

* User-friendly menu (Register / Login / Exit)
* Password hashing using **SHA-256**
* Strong password validation:

  * At least 8 characters
  * Contains uppercase, lowercase, digit, and special character
* File-based user storage (`users.txt`)
* Error handling for duplicate usernames and invalid inputs

### Streamlit Web Version

* Interactive interface for registration and login
* Real-time feedback (success, warning, or error messages)
* Password strength validation with visual cues
* Lightweight file-based storage
* Sidebar navigation for easy menu switching

---

##  Installation & Setup

### 1️ Clone the repository

```bash
git clone https://github.com/<your-username>/user-registration-login-system.git
cd user-registration-login-system
```

### 2️ Set up a virtual environment (optional but recommended)

```bash
python -m venv venv
source venv/bin/activate      # On Mac/Linux
venv\Scripts\activate         # On Windows
```

### 3️ Install dependencies

```bash
pip install streamlit
```

---

##  Running the Project

###  Console Version

Run in Jupyter Notebook or directly with Python:

```bash
python main.ipynb
```

###  Streamlit Version

Run the web interface:

```bash
streamlit run streamlit_app.py
```

Then open the provided local URL (e.g. `http://localhost:8501`) in your browser.

---

##  Password Rules

A valid password must contain:

* ✅ Minimum 8 characters
* ✅ At least one uppercase letter
* ✅ At least one lowercase letter
* ✅ At least one digit
* ✅ At least one special symbol (`!@#$%^&*`)

---

##  Example Interaction

### Console Output

```
Menu:
1. Register
2. Login
3. Exit

Select an option (1/2/3): 1
Enter a new username: khalid
Enter a new password: Khalid234#@
✅ Registration Successful!
```

### Streamlit App

* Navigate to **Register** in the sidebar
* Enter username & password
* Click **Register**
* Then go to **Login** to access your account

---

##  Concepts Demonstrated

* Object-Oriented Programming (Class `User`)
* File Handling (read/write operations)
* Regular Expressions for validation
* Secure password hashing (`hashlib`)
* Streamlit UI design for simplicity and interactivity







