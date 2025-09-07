# 🥔 Python Virtual Environment

## 1️⃣ Open your terminal

* Use **Command Prompt** or **PowerShell**.
* Navigate to your project folder:

```bash
cd C:\Projects_研修\Python
```

---

## 2️⃣ Create a virtual environment

### Using default Python (current `python`):

```bash
python -m venv potato
```

* Creates a folder `potato` for the virtual environment.
* You can replace `potato` with any name (`venv`, `lucy`, etc.).

### Using a specific Python version (if multiple installed):

```bash
C:\Python310\python.exe -m venv potato
```

* This ensures the venv uses Python 3.10 even if 3.11 or 3.13 is installed.

---

## 3️⃣ Activate the virtual environment

### Command Prompt (cmd.exe):

```bash
potato\Scripts\activate
```

### PowerShell:

```bash
potato\Scripts\Activate.ps1
```

* After activation, your prompt changes:

```
(potato) C:\Projects_研修\Python>
```

* This means all `python` and `pip` commands now use the `potato` venv.

---

## 4️⃣ Deactivate the virtual environment

```bash
deactivate
```

* Returns to **system Python**.
* Prompt will no longer show `(potato)`.

---

## 5️⃣ Check which Python is being used

```bash
python --version
python -c "import sys; print(sys.executable)"
```

* Output shows the Python version and executable path inside the venv.

---

## 6️⃣ Install packages inside venv

```bash
pip install numpy pandas matplotlib scikit-learn
```

* Packages installed **only inside this venv**.
* Other projects or system Python are unaffected.

---

## 7️⃣ List installed packages

```bash
pip list
```

* Shows all packages installed in the venv.

---

## 8️⃣ Freeze packages (for requirements file)

```bash
pip freeze > requirements.txt
```

* Saves all installed packages and versions to `requirements.txt`.
* Useful to replicate the environment elsewhere.

---

## 9️⃣ Install packages from a requirements file

```bash
pip install -r requirements.txt
```

* Installs all packages listed in the file.

---

## 10️⃣ Delete a virtual environment

* Just **delete the venv folder**:

```
C:\Projects_研修\Python\potato\   ← delete this folder
```

* No special command needed.

---

## 11️⃣ Upgrade pip inside the venv (optional but recommended)

```bash
python -m pip install --upgrade pip
```

* Ensures you have the latest pip version for installing packages.

---

## ✅ Summary Workflow Example

```bash
# Navigate to project folder
cd C:\Projects_研修\Python

# Create virtual environment
python -m venv potato

# Activate it
potato\Scripts\activate

# Check Python version inside venv
python --version

# Upgrade pip
python -m pip install --upgrade pip

# Install packages
pip install numpy pandas matplotlib scikit-learn

# List installed packages
pip list

# Freeze packages
pip freeze > requirements.txt

# Deactivate venv
deactivate
```

---

