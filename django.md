Tip: to enlarge your pyCharm editor 
```
In the Settings/Preferences dialog ( Ctrl+Alt+S ), go to Editor | General (Mouse Control section). Select the Change font size with Ctrl+Mouse Wheel in option. Return to the editor, press and hold Ctrl , and using the mouse wheel, adjust the font size.
```

1. Installing `django`
   - open your project terminal in the `pyCharm` and type `pip install django==2.1` where 2.1 is the version number

2. Create your project with django
   - in the terminal type `django-admin startproject yourProjectName .` this period tell that your project was in current folder
   
3. To run your project type `python manage.py runserver`
   - `manage.py` is the module to manage django project

4. Create `app` in your project (use multiple apps to control your project)
   - each `app` is actually the python's `package`
   - type `python manage.py startapp appname` 
   - python will create a package folder called `appname` for you and you can reuse it in your project or
     you can public it in the `pip api` for other people to use it
   - your will have a file called `admin.py` it is your login logout panel administrator CRUD
   - `apps.py` is your project configuration file
   
5. Create your View
   - open our `views.py` module
   - create a function with the `http request parameter` as below
     ```python
       from django.http import HttpResponse
       from django.shortcuts import render

       def index(request):
       return HttpResponse('Hello World')
     ```

6. URL Mapping
   - to tell dJango that when user call /products -> index we need to Map the URL(Uniform Resource Locator -> Address)
   - go to our project app and create a python file called `urls` you must name it `urls` as requested by django
     ```python
     from django.urls import path
     from . import views
     # '' mean the root path
     urlpatterns = [
        path('', views.index)
     ]
     ```
    - Next we need to tell django where is our app
      - go to our project folder and select `urls.py` and type the following
      - we need to add `include` in the `from django.urls import path`
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('products/', include('products.urls'))
]
```
   - to navigate to `new` path `products\new` create a new function in the views and add its path in the app's `urls`
```python
def new(request):
    return HttpResponse('New Page')
```
``` python
urlpatterns = [
    path('', views.index),
    path('new', views.new)
]
```
7. Models
  - in the app models.py create a new class called `Product`
  - we need to inherit all the models module into the class
  - this models.Model contain all the behavior we want to CRUD it to database
```python
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=255) #to prevent hacker to input something strange
    price = models.FloatField()
    stock = models.IntegerField()
    image = models.CharField(max_length=2083) #2083 is the max standard length in the input field
```

8. Migrations 
   - Use the models to create database table to storing product
   - go to browser and search for `db browser for sqlite` https://sqlitebrowser.org/
   - and drag and drop our database file `db.sqlite3` from our pyCharm








