### home
||||
|---|---|---|
| ■ [Installing django| `pip install django==2.1.5`||
| ■ Install django Rest FrameWork| `pip install djangorestframework`|to create rest api|
| ■ to disable the django domain security issue| `pip install django-cors-headers`|by default django block the request from other domain |
| ■ Create a project| `django-admin startproject projectName`|at the project folder address bar type `cmd`|
| ■ Create app| `python manage.py startapp appName `||
| ■ [Register the app in settings.py](#Register-App)| ||
| ■ Run the project| `python manage.py runserver`||
| ■ [Create Model](#Models)| ||
| ■ Install database adpter| `pip install psycopg2`|to enable connection with postgresql, next goto pgadmin to create a database |
| ■ [Setup database in settings.py](#Setup-Database)| ||
| ■ Create table by migration| `python manage.py makemigrations EmployeeApp` `python manage.py migrate EmployeeApp`|makemigration for our App and migrate to create the table in the database |\
| ■ [Create Serializers](#Serializers)| serializers help to convert the complex type of model instances into native of python data type that can be easily render by python into json or xml data type ||
| ■ [Create App URL](#Create-App-URL)| The url() function in Django has been deprecated, upgrade to Django-4.0 or further, and thus should make use of [re_path(…) [Django-doc]](https://docs.djangoproject.com/en/3.1/ref/urls/#re-path) instead.||

### Register App
[home](#home)
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'corsheaders',
    'EmployeeApp.apps.EmployeeappConfig'
]
```
we need to add the `corsheaders.middleware.CorsMiddleware` in the MIDDLEWARE as well
```python
MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```
we also need to add the following line as well
```python
CORS_ORIGIN_ALLOW_ALL = True # allow all the domain and it is not recommended in the production
```

### Models
[home](#home)
```python
from django.db import models

class Departments(models.Model):
    DepartmentId = models.AutoField(primary_key=True)
    DepartmentName = models.CharField(max_length=500)

class Employees(models.Model):
    EmployeeId = models.AutoField(primary_key=True)
    EmployeeName = models.CharField(max_length=500)
    Department = models.CharField(max_length=500)
    DateOfJoining = models.DateField()
    PhotoFileName = models.CharField(max_length=500)
```

### Setup Database
[home](#home)
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'django',
        'USER': 'postgres',
        'PASSWORD': 'potato',
        'HOST': 'localhost',
        'PORT': '5432'
    }
}
```
### Serializers
[home](#home)
```python
from rest_framework import serializers
from EmployeeApp.models import Departments,Employees

class DepartmentSerializer(serializers.ModelSerializer):
    class Meta:
        model=Departments
        fields=('DepartmentId','DepartmentName')

class EmployeeSerializer(serializers.ModelSerializer):
    class Meta:
        model=Employees
        fields=('EmployeeId','EmployeeName','Department','DateOfJoining','PhotoFileName')
```

### Create-App-url
[home](#home)
```python
from django.urls import include, re_path
from EmployeeApp import views


urlpatterns=[
    re_path(r'^department$', views.departmentApi),
    re_path(r'^department/([0-9]+)$', views.departmentApi)
]
```