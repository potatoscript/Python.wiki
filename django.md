Tip: to enlarge your pyCharm editor 
```
In the Settings/Preferences dialog ( Ctrl+Alt+S ), go to Editor | General (Mouse Control section). Select the Change font size with Ctrl+Mouse Wheel in option. Return to the editor, press and hold Ctrl , and using the mouse wheel, adjust the font size.
```
### home
https://www.codingforentrepreneurs.com/guides/install-python-on-windows/
|||
|---|---|
| ■ [Installing django](#Installing)| `pip install django==2.1.5`|
| ■ [Create Virtual environment](#Create-Virtual-Environment)| `python -m venv myenvname`|
| ■ Create django project |`django-admin startproject yourProjectName .` where the period tell that your project was in current folder|
| ■ Run project| `python manage.py runserver` where `manage.py` is the module to manage django project|
| ■ [Create `app` in your project](#Create-App)| use multiple apps to control your project|
| ■ [Create your View](#Create-View)||
| ■ [URL Mapping](#URL-Mapping)||
| ■ [Model](#Model)||
| ■ [Migrations](#Migrations)||
| ■ [Admin](#Admin)||

[home](#home)
### Installing
   - open your project terminal in the `pyCharm` and type `pip install django==2.1.5` where 2.1 is the version number
   - If you are in Windows and the error mentions something like: `... Connection aborted.', PermissionError ...`
     Make sure you open the CMD with "Run as Administrator"

[home](#home)
### Create-Virtual-Environment
   - type `pwd` to see your location\
   - to create virtual env type `python -m venv potatoscript` - potatoscript is your env name
   - to activate the virtual env type `.\potatoscript\Scripts\activate` 
   - Deactivate and reactivate To deactivate, just type: `(potatoscript) deactivate`
     To reactivate type: `.\potatoscript\Scripts\activate`

[home](#home)
### Create-App
   - each `app` is actually the python's `package`
   - type `python manage.py startapp appname` 
   - python will create a package folder called `appname` for you and you can reuse it in your project or
     you can public it in the `pip api` for other people to use it
   - your will have a file called `admin.py` it is your login logout panel administrator CRUD
   - `apps.py` is your project configuration file

[home](#home)   
### Create-View
   - open our `views.py` module
   - create a function with the `http request parameter` as below
     ```python
       from django.http import HttpResponse
       from django.shortcuts import render

       def index(request):
       return HttpResponse('Hello World')
     ```

[home](#home)
### URL-Mapping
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
- another way of mapping the url is just using one urls.py file as below
```python
from django.contrib import admin
from django.urls import path
from products.views import index, new, about

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', index, name = 'index'),
    path('new/', new),
    path('about/', about),
]
```

[home](#home)
### Model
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

[home](#home)
### Migrations 
   - Use the models to create database table to storing product
   - go to browser and search for `db browser for sqlite` https://sqlitebrowser.org/
     install the sqlite into our machine
   - and drag and drop our database file `db.sqlite3` from our pyCharm
   - next go to our project folder and open `setting.py` and look for `INSTALLED_APPS`
     and include our `ProductsCongfig` path into it. To let django know where is our app
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'products.apps.ProductsConfig'
]
```
   - to auto create the table with the column fields as in our model type the following in the terminal
     `python manage.py makemigrations`
   - to generate our db table run the following in the terminal
     django will look for the pending migration
     `python manage.py migrate`

[home](#home)
### Admin
  - django by default come with the administration panel 
  - let create a super user -> in the terminal `python manage.py createsuperuser`
  - it can let you manage your user just one line code as above and it also can let you manage your products
    - open the admin.py and type the following -> it tell django to register our Product into the admin
```python
from django.contrib import admin
from .models import Product

admin.site.register(Product)
```
![image](https://user-images.githubusercontent.com/55839355/178127999-346dbd4f-93ee-42b0-b7cc-a496349ac891.png)





