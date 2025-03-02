# **🚀 Flask Framework – Step-by-Step Guide 🎯**  

Flask is a **lightweight web framework** for Python that makes it easy to build web applications and REST APIs. Unlike Django, Flask follows a **micro-framework** approach, meaning it's minimalistic and flexible.  

---

# **📌 1. Installing Flask**  

### **✅ Step 1: Create a Virtual Environment (Recommended)**  
```sh
python -m venv myenv
```
✔ This creates a virtual environment named `myenv`.  

### **✅ Step 2: Activate the Virtual Environment**  
- **Windows:**  
  ```sh
  myenv\Scripts\activate
  ```
- **Mac/Linux:**  
  ```sh
  source myenv/bin/activate
  ```

### **✅ Step 3: Install Flask**  
```sh
pip install flask
```
✔ Flask is now installed! 🎉  

---

# **📌 2. Creating a Simple Flask App**  

### **✅ Step 1: Create `app.py`**  
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello, Flask!"

if __name__ == "__main__":
    app.run(debug=True)
```
✔ This creates a basic Flask app.  

### **✅ Step 2: Run the Flask App**  
```sh
python app.py
```
✔ Open **http://127.0.0.1:5000/** → You should see **"Hello, Flask!"** 🎯  

---

# **📌 3. Flask Project Structure**  
A basic Flask project structure looks like this:  

```
my_flask_app/
│── static/          # CSS, JS, images
│── templates/       # HTML files
│── app.py          # Main app
│── requirements.txt # Dependencies
│── venv/           # Virtual environment
```

---

# **📌 4. Routing in Flask**  
Routing defines URLs for different pages.  

### **✅ Example: Multiple Routes**  
```python
@app.route('/about')
def about():
    return "This is the About Page"

@app.route('/user/<name>')
def user(name):
    return f"Hello, {name}!"
```
✔ `http://127.0.0.1:5000/user/Lucy` → **"Hello, Lucy!"**  

---

# **📌 5. Flask Templates (HTML Frontend)**  
Flask uses **Jinja2** templating to separate HTML from Python logic.  

### **✅ Step 1: Create a `templates` Folder**  
```
my_flask_app/
│── templates/
│   │── index.html
```

### **✅ Step 2: Create `index.html`**  
```html
<!DOCTYPE html>
<html>
<head>
    <title>Flask App</title>
</head>
<body>
    <h1>Welcome, {{ name }}!</h1>
</body>
</html>
```

### **✅ Step 3: Modify `app.py` to Use Templates**  
```python
from flask import render_template

@app.route('/welcome/<name>')
def welcome(name):
    return render_template("index.html", name=name)
```
✔ `http://127.0.0.1:5000/welcome/Lucy` → **"Welcome, Lucy!"**  

---

# **📌 6. Handling Forms in Flask**  
Flask uses `request` to handle form submissions.  

### **✅ Step 1: Create `form.html` in `templates/`**  
```html
<form method="POST">
    <input type="text" name="username" placeholder="Enter your name">
    <button type="submit">Submit</button>
</form>
```

### **✅ Step 2: Handle Form Submission in `app.py`**  
```python
from flask import request

@app.route('/form', methods=['GET', 'POST'])
def form():
    if request.method == "POST":
        name = request.form['username']
        return f"Hello, {name}!"
    return render_template("form.html")
```
✔ Now you can enter your name and see a greeting!  

---

# **📌 7. Flask with Databases (SQLite)**  
Flask integrates well with databases like SQLite and PostgreSQL.  

### **✅ Step 1: Install Flask-SQLAlchemy**  
```sh
pip install flask-sqlalchemy
```

### **✅ Step 2: Configure SQLite in `app.py`**  
```python
from flask_sqlalchemy import SQLAlchemy

app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///database.db'
db = SQLAlchemy(app)
```

### **✅ Step 3: Create a Model**  
```python
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
```

### **✅ Step 4: Create the Database**  
```sh
python
>>> from app import db
>>> db.create_all()
```
✔ Now you have a working database! 🎯  

---

# **📌 8. Flask REST API (Flask-RESTful)**  
To create REST APIs in Flask, install **Flask-RESTful**:  
```sh
pip install flask-restful
```

### **✅ Step 1: Create an API Endpoint**  
```python
from flask_restful import Resource, Api

api = Api(app)

class HelloAPI(Resource):
    def get(self):
        return {"message": "Hello, API!"}

api.add_resource(HelloAPI, "/api")
```
✔ Visit **http://127.0.0.1:5000/api** → You’ll see `{"message": "Hello, API!"}`  

---

# **📌 9. Flask Authentication (Login & Signup)**  
Flask provides session-based authentication.  

### **✅ Step 1: Install Flask-Login**  
```sh
pip install flask-login
```

### **✅ Step 2: Set Up Authentication**  
```python
from flask_login import LoginManager, UserMixin, login_user, login_required

login_manager = LoginManager(app)

class User(UserMixin):
    pass

@app.route('/login', methods=['POST'])
def login():
    user = User()
    login_user(user)
    return "Logged in!"

@app.route('/dashboard')
@login_required
def dashboard():
    return "Welcome to the Dashboard!"
```
✔ After login, users can access **/dashboard**.  

---

# **📌 10. Flask Deployment**  
To deploy Flask, use **Gunicorn & Heroku**.  

### **✅ Step 1: Install Gunicorn**  
```sh
pip install gunicorn
```

### **✅ Step 2: Run Flask with Gunicorn**  
```sh
gunicorn app:app
```
✔ Now Flask is running in production mode! 🎯  

