### home
||||
|---|---|---|
| 1. [Installing django| `pip install django==2.1.5`||
| 2. Install django Rest FrameWork| `pip install djangorestframework`|to create rest api|
| 3. to disable the django domain security issue| `pip install django-cors-headers`|by default django block the request from other domain |
| 4. Create a project| `django-admin startproject projectName`|at the project folder address bar type `cmd`|
| 5. Create app| `python manage.py startapp appName `||
| 6. [Register the app in settings.py](#Register-App)| ||
| 7. Run the project| `python manage.py runserver`||
| 8. [Create Model](#Models)| ||
| 9. Install database adpter| `pip install psycopg2`|to enable connection with postgresql, next goto pgadmin to create a database |
| 10. [Setup database in settings.py](#Setup-Database)| ||
| 11. Create table by migration| `python manage.py makemigrations EmployeeApp` `python manage.py migrate EmployeeApp`|makemigration for our App and migrate to create the table in the database |\
| 12. [Create Serializers](#Serializers)| serializers help to convert the complex type of model instances into native of python data type that can be easily render by python into json or xml data type ||
| 13. [Create Views](#Views)| ||
| 14. [Create App URL](#Create-App-URL)| The url() function in Django has been deprecated, upgrade to Django-4.0 or further, and thus should make use of [re_path(…) [Django-doc]](https://docs.djangoproject.com/en/3.1/ref/urls/#re-path) instead.||
| 15. [Use Media](#Media-Folder)| Create Media Folder and use it ||
| 16. [Create UI Front End](#Create-UI)| Front End Interface to make request to Back End Django ||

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

### Views
[home](#home)
```python
from django.shortcuts import render
from django.views.decorators.csrf import  csrf_exempt
from rest_framework.parsers import JSONParser
from django.http.response import JsonResponse

from EmployeeApp.models import Departments,Employees
from EmployeeApp.serializers import DepartmentSerializer,EmployeeSerializer

@csrf_exempt
def departmentApi(request,id=0):
    if request.method=='GET':
        departments = Departments.objects.all()
        departments_serializer=DepartmentSerializer(departments,many=True)
        return JsonResponse(departments_serializer.data,safe=False)
    elif request.method=='POST':
        department_data=JSONParser().parse(request)
        departments_serializer=DepartmentSerializer(data=department_data)
        if departments_serializer.is_valid():
            departments_serializer.save()
            return JsonResponse("Added Successfully",safe=False)
        return JsonResponse('Failed to Add',safe=False)
    elif request.method=='PUT':
        department_data=JSONParser().parse(request)
        department=Departments.objects.get(DepartmentId=department_data['DepartmentId'])
        departments_serializer=DepartmentSerializer(department,data=department_data)
        if departments_serializer.is_valid():
            departments_serializer.save()
            return JsonResponse("Update Successfully",safe=False)
        return JsonResponse("Failed to Update")
    elif request.method=='DELETE':
        department=Departments.objects.get(DepartmentId=id)
        department.delete()
        return JsonResponse("Deleted Successfully",safe=False)
       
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

### Media Folder
[home](#home)
- Create a folder named `Photos`
- to use the folder need to do some setting in the `settings.py`
```python
from pathlib import Path
import os

BASE_DIR=Path(__file__).resolve(strict=True).parent.parent
MEDIA_URL = '/Photos'
MEDIA_ROOT=os.path.join(BASE_DIR,"Photos")
```
- create API for it in the views.py
```python
from django.core.files.storage import default_storage

@csrf_exempt
def SaveFile(request):
    file=request.Files['file']
    file_name=default_storage.save(file.name,file)
    return JsonResponse(file_name,safe=False)
```
- Next add a url
```python
from django.conf.urls.static import static
from django.conf import settings

urlpatterns=[
    re_path(r'^department$', views.departmentApi),
    re_path(r'^department/([0-9]+)$', views.departmentApi),

    re_path(r'^employee$', views.employeeApi),
    re_path(r'^employee/([0-9]+)$', views.employeeApi),

    re_path(r'^employee/savefile',views.SaveFile)
]+static(settings.MEDIA_URL,document_root=settings.MEDIA_ROOT)
```
### Create UI
[home](#home)
- Install vue cli `npm install -g @vue/cli`
- Install axios `npm i axios --global `
- Install boostrap `npm i bootstrap`
- Create project `vue create ui` ui is the project name
- `npm install` NPM is used to manage dependencies for packages. If you were to unpack a framework and use it outside NPM, you would have to do this every time you want to update the framework. 
- npm run serve
- import the boostrap in the `main.js`
```vue.js
import { createApp } from "vue";
import App from "./App.vue";
import router from "./router";
import "bootstrap";
import "bootstrap/dist/css/bootstrap.min.css";
createApp(App).use(router).mount("#app");
```
- Set the API URL in the assets/js/variables.js
```vue.js
const variables = {
    API_URL: "http://127.0.0.1:8000/",
    PHOTO_URL: "http://localhost:8000/Photos/",
  }; 
  export default variables;
```
- create a view page called `DepartmentView.vue`
```vue.js
<template>
  <div>
    <div class="about">
      <h1>This is an Department page</h1>
    </div>
    <div>
      <button
        type="button"
        class="btn btn-primary m-2 fload-end"
        data-bs-toggle="modal"
        data-bs-target="#exampleModal"
        @click="addClick()"
      >
        Add Department
      </button>
      <table class="table table-striped">
        <thead>
          <tr>
            <th>DepartmentId</th>
            <th>DepartmentName</th>
            <th>Options</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="dep in departments" :key="dep.DepartmentId">
            <td>{{ dep.DepartmentId }}</td>
            <td>{{ dep.DepartmentName }}</td>
            <td>
              <button
                type="button"
                class="btn btn-light mr-1"
                data-bs-toggle="modal"
                data-bs-target="#exampleModal"
                @click="editClick(dep)"
              >
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  width="16"
                  height="16"
                  fill="currentColor"
                  class="bi bi-pencil-fill"
                  viewBox="0 0 16 16"
                >
                  <path
                    d="M12.854.146a.5.5 0 0 0-.707 0L10.5 1.793 14.207 5.5l1.647-1.646a.5.5 0 0 0 0-.708l-3-3zm.646 6.061L9.793 2.5 3.293 9H3.5a.5.5 0 0 1 .5.5v.5h.5a.5.5 0 0 1 .5.5v.5h.5a.5.5 0 0 1 .5.5v.5h.5a.5.5 0 0 1 .5.5v.207l6.5-6.5zm-7.468 7.468A.5.5 0 0 1 6 13.5V13h-.5a.5.5 0 0 1-.5-.5V12h-.5a.5.5 0 0 1-.5-.5V11h-.5a.5.5 0 0 1-.5-.5V10h-.5a.499.499 0 0 1-.175-.032l-.179.178a.5.5 0 0 0-.11.168l-2 5a.5.5 0 0 0 .65.65l5-2a.5.5 0 0 0 .168-.11l.178-.178z"
                  />
                </svg>
              </button>
              <button
                type="button"
                class="btn btn-light mr-1"
                @click="deleteClick(dep.DepartmentId)"
              >
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  width="16"
                  height="16"
                  fill="currentColor"
                  class="bi bi-trash"
                  viewBox="0 0 16 16"
                >
                  <path
                    d="M5.5 5.5A.5.5 0 0 1 6 6v6a.5.5 0 0 1-1 0V6a.5.5 0 0 1 .5-.5zm2.5 0a.5.5 0 0 1 .5.5v6a.5.5 0 0 1-1 0V6a.5.5 0 0 1 .5-.5zm3 .5a.5.5 0 0 0-1 0v6a.5.5 0 0 0 1 0V6z"
                  />
                  <path
                    fill-rule="evenodd"
                    d="M14.5 3a1 1 0 0 1-1 1H13v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V4h-.5a1 1 0 0 1-1-1V2a1 1 0 0 1 1-1H6a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1h3.5a1 1 0 0 1 1 1v1zM4.118 4 4 4.059V13a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1V4.059L11.882 4H4.118zM2.5 3V2h11v1h-11z"
                  />
                </svg>
              </button>
            </td>
          </tr>
        </tbody>
      </table>

      <div
        class="modal fade"
        id="exampleModal"
        tabindex="-1"
        aria-labelledby="exampleModalLable"
        aria-hidden="true"
      >
        <div class="modal-dialog modal-lg modal-dialog-centered">
          <div class="modal-content">
            <div class="modal-header">
              <h5 class="modal-title" id="exampleModalLabel">
                {{ modalTitle }}
              </h5>
              <button
                type="button"
                class="btn-close"
                data-bs-dismiss="modal"
                arial-label="Close"
              ></button>
            </div>
            <div class="modal-body">
              <div class="input-group mb-3">
                <span class="input-group-text">Department Name</span>
                <input
                  type="text"
                  class="form-control"
                  v-model="DepartmentName"
                />
              </div>
              <button
                type="button"
                @click="createClick()"
                v-if="DepartmentId == 0"
                class="btn btn-primary"
              >
                Create
              </button>
              <button
                type="button"
                @click="updateClick()"
                v-if="DepartmentId != 0"
                class="btn btn-primary"
              >
                Update
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script>
import variables from "../assets/js/variables.js";
import axios from "axios";
export default {
  setup() {},
  data() {
    return {
      departments: [],
      modalTitle: "",
      DepartmentName: "",
      DepartmentId: 0,
    };
  },
  methods: {
    refreshData() {
      axios.get(variables.API_URL + "department").then((response) => {
        this.departments = response.data;
      });
    },
    addClick() {
      this.modalTitle = "Add Department";
      this.DepartmentId = 0;
      this.DepartmentName = "";
    },
    editClick(dep) {
      this.modelTitle = "Edit Department";
      this.DepartmentId = dep.DepartmentId;
      this.DepartmentName = dep.DepartmentName;
    },
    createClick() {
      axios
        .post(variables.API_URL + "department", {
          DepartmentName: this.DepartmentName,
        })
        .then((response) => {
          this.refreshData();
          alert(response.data);
        });
    },
    updateClick() {
      axios
        .put(variables.API_URL + "department", {
          DepartmentId: this.DepartmentId,
          DepartmentName: this.DepartmentName,
        })
        .then((response) => {
          this.refreshData();
          alert(response.data);
        });
    },
    deleteClick(id) {
      if (!confirm("Delete the data?")) {
        return;
      }
      axios.delete(variables.API_URL + "department/" + id).then((response) => {
        this.refreshData();
      });
    },
  },
  mounted: function () {
    this.refreshData();
  },
};
</script>

```
- refer the viewpage inside our main page called `App.vue` with router link
```vue.js
<template>
  <div>
    <h3 class="d-flex justify-content-center">Vue JS Front End</h3>
    <nav class="navbar navbar-expand-sm bg-light navbar-dark">
      <ul class="navbar-nav">
        <li class="nav-item m-1">
          <router-link class="btn btn-light btn-outline-primary" to="/"
            >Home</router-link
          >
        </li>
        <li class="nav-item m-1">
          <router-link
            class="btn btn-light btn-outline-primary"
            :to="{ name: 'employee' }"
            >Employee</router-link
          >
        </li>
        <li class="nav-item m-1">
          <router-link
            class="btn btn-light btn-outline-primary"
            :to="{ name: 'department' }"
            >Department</router-link
          >
        </li>
      </ul>
    </nav>
    <router-view />
  </div>
</template>
<style>
#nav {
  padding: 30px;
}
#nav a {
  font-weight: bold;
  color: #2c3e50;
  text-decoration: none;
  padding: 10px;
  border-radius: 4px;
}
#nav a.router-link-exact-active {
  color: white;
  background: crimson;
}
</style>
```
- create the router link in `router/index.js`
```vue.js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'
const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    path: '/department',
    name: 'department',
    // route level code-splitting
    // this generates a separate chunk (about.[hash].js) for this route
    // which is lazy-loaded when the route is visited.
    component: () => import('../views/DepartmentView.vue')
  },
  {
    path: '/employee',
    name: 'employee',
    component: () => import('../views/EmployeeView.vue')
  }
]

const router = createRouter({
  history: createWebHistory(process.env.BASE_URL),
  routes
})
export default router
```













