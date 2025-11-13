
# 🗒️ TO DO App (Django)

This is a **simple todo App** built using **Django**.  
It allows you to create and manage notes in a clean web interface.

---

## ⚙️ Prerequisites

Before running the app, make sure you have **Python**, **pip**, and **venv** installed.

### 🪟 On Windows:
Open **Command Prompt (cmd)** or **PowerShell**, then check:
```bash
python --version
pip --version
````

### 🐧 On Ubuntu / Linux:

Check versions using:

```bash
python3 --version
pip3 --version
```

---

## 🧩 If Python, pip, or venv are NOT Installed

### 🪟 Windows Installation:

1. Download and install Python from 👉 [https://www.python.org/downloads/](https://www.python.org/downloads/)
2. While installing, **tick the option "Add Python to PATH"**.
3. Then open Command Prompt and verify:

   ```bash
   python --version
   pip --version
   ```

---

### 🐧 Ubuntu / Linux Installation:

Run these commands one by one:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3 -y
sudo apt install python3-pip -y
sudo apt install python3.10-venv -y
```

> ⚠️ **Note:**
> Python commands can vary between systems.
> Use `python`, `py`, or `python3` depending on what works on your machine.

---

## 🚀 Setup Instructions

### 🪟 Windows Setup

1. Open Command Prompt and clone the repository in **C drive**:

   ```bash
   cd C:\
   git clone https://github.com/prathmesh-ghatmal/python_lab3.git
   cd python_lab3
   ```

2. Create a virtual environment:

   ```bash
   python -m venv venv
   ```

3. Activate the virtual environment:

   ```bash
   venv\Scripts\activate
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Run migrations:

   ```bash
   python manage.py migrate
   ```

6. Start the development server:

   ```bash
   python manage.py runserver
   ```

7. Visit the app in your browser:
   👉 [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

---

### 🐧 Ubuntu / Linux Setup

1. Open terminal and clone the repository:

   ```bash
   git clone https://github.com/prathmesh-ghatmal/python_lab3.git
   cd python_lab3
   ```

2. Create a virtual environment:

   ```bash
   python3 -m venv venv
   ```

3. Activate the virtual environment:

   ```bash
   source venv/bin/activate
   ```

4. Install dependencies:

   ```bash
   pip3 install -r requirements.txt
   ```

5. Run migrations:

   ```bash
   python3 manage.py migrate
   ```

6. Start the development server:

   ```bash
   python3 manage.py runserver
   ```

7. Open your browser and visit:
   👉 [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

---

## ✅ Summary

| Step             | Windows                           | Ubuntu/Linux                       |
| ---------------- | --------------------------------- | ---------------------------------- |
| Clone Repo       | ✅                                 | ✅                                  |
| Create venv      | `python -m venv venv`             | `python3 -m venv venv`             |
| Activate venv    | `venv\Scripts\activate`           | `source venv/bin/activate`         |
| Install packages | `pip install -r requirements.txt` | `pip3 install -r requirements.txt` |
| Run migrations   | `python manage.py migrate`        | `python3 manage.py migrate`        |
| Start Server     | `python manage.py runserver`      | `python3 manage.py runserver`      |

---

## 💡 Tip

If you face an error like:

```
'python' is not recognized as an internal or external command
```

Try using:

```
py
```

or

```
python3
```

---

🎉 You’re all set!
Your **To do App** should now be running locally on your system.




