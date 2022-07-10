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
   - your will have a file called `admin.py` it is 