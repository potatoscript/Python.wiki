### home
||||
|---|---|---|
| ■ [Installing django| `pip install django==2.1.5`||
| ■ Install django Rest FrameWork| `pip install djangorestframework`|to create rest api|
| ■ to disable the django domain security issue| `pip install django-cors-headers`|by default django block the request from other domain |
| ■ Create a project| `django-admin startproject projectName`|at the project folder address bar type `cmd`|
| ■ Create app| `python manage.py startapp appName `||
| ■ Run the project| `python manage.py runserver`||
| ■ [Create App URL](#Create-App-URL)| The url() function in Django has been deprecated, upgrade to Django-4.0 or further, and thus should make use of [re_path(…) [Django-doc]](https://docs.djangoproject.com/en/3.1/ref/urls/#re-path) instead.|

[home](#home)
### Create-App-url
```python
from django.urls import include, re_path
from EmployeeApp import views


urlpatterns=[
    re_path(r'^department$', views.departmentApi),
    re_path(r'^department/([0-9]+)$', views.departmentApi)
]
```