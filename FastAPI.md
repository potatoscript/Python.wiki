# **🚀 FastAPI – The Modern Python Web Framework 🎯**  

FastAPI is a **high-performance web framework** for building APIs with Python. It's faster than Flask and includes built-in support for **asynchronous programming**, **data validation**, and **automatic API documentation**.  

---

## **📌 1. Installing FastAPI**  

### **✅ Step 1: Create a Virtual Environment**  
```sh
python -m venv myenv
```

### **✅ Step 2: Activate the Virtual Environment**  
- **Windows:**  
  ```sh
  myenv\Scripts\activate
  ```
- **Mac/Linux:**  
  ```sh
  source myenv/bin/activate
  ```

### **✅ Step 3: Install FastAPI & Uvicorn (ASGI Server)**  
```sh
pip install fastapi uvicorn
```
✔ FastAPI is now installed! 🎉  

---

## **📌 2. Creating a Simple FastAPI App**  

### **✅ Step 1: Create `main.py`**  
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Hello, FastAPI!"}
```

### **✅ Step 2: Run the FastAPI App with Uvicorn**  
```sh
uvicorn main:app --reload
```
✔ Open **http://127.0.0.1:8000/** → You should see `{"message": "Hello, FastAPI!"}` 🎯  

---

## **📌 3. FastAPI Automatic Documentation**  
FastAPI provides built-in API documentation:  

- **Swagger UI:**  
  👉 Visit **http://127.0.0.1:8000/docs**  
- **Redoc UI:**  
  👉 Visit **http://127.0.0.1:8000/redoc**  

---

## **📌 4. Creating API Endpoints**  

### **✅ Path Parameters**  
```python
@app.get("/user/{name}")
def greet_user(name: str):
    return {"message": f"Hello, {name}!"}
```
✔ `http://127.0.0.1:8000/user/Lucy` → `{"message": "Hello, Lucy!"}`  

### **✅ Query Parameters**  
```python
@app.get("/items/")
def get_item(name: str, price: float):
    return {"name": name, "price": price}
```
✔ `http://127.0.0.1:8000/items/?name=Apple&price=2.5`  

### **✅ Request Body (POST Request)**  
```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float
    in_stock: bool

@app.post("/add-item/")
def add_item(item: Item):
    return {"message": f"Added {item.name} with price {item.price}"}
```
✔ Send a **POST request** with JSON data:  
```json
{
  "name": "Laptop",
  "price": 999.99,
  "in_stock": true
}
```

---

## **📌 5. FastAPI with Databases (SQLite & PostgreSQL)**  

### **✅ Step 1: Install SQLAlchemy & Databases**  
```sh
pip install sqlalchemy databases sqlite
```

### **✅ Step 2: Configure Database in `main.py`**  
```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "sqlite:///./test.db"
engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()
```

### **✅ Step 3: Create a User Model**  
```python
class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, index=True)
```

### **✅ Step 4: Create the Database**  
```sh
python
>>> from main import Base, engine
>>> Base.metadata.create_all(bind=engine)
```
✔ Now you have a database with a `users` table! 🎯  

---

## **📌 6. FastAPI Authentication with JWT**  

### **✅ Step 1: Install JWT Library**  
```sh
pip install pyjwt passlib[bcrypt]
```

### **✅ Step 2: Create JWT Authentication**  
```python
from datetime import datetime, timedelta
import jwt
from passlib.context import CryptContext

SECRET_KEY = "your_secret_key"
ALGORITHM = "HS256"

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def create_access_token(data: dict):
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=30)
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
```

✔ Now, users can authenticate with **JWT tokens**! 🎯  

---

## **📌 7. FastAPI Asynchronous API**  
FastAPI supports **async & await** for high-performance APIs.  

```python
import asyncio

@app.get("/async-task")
async def async_task():
    await asyncio.sleep(2)
    return {"message": "Async task completed!"}
```
✔ The API **does not block other requests** while waiting! 🚀  

---

## **📌 8. Deploying FastAPI**  

### **✅ Step 1: Install Gunicorn**  
```sh
pip install gunicorn
```

### **✅ Step 2: Run FastAPI with Gunicorn & Uvicorn**  
```sh
gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```
✔ FastAPI is now running in production mode! 🎯  

