Repo link https://github.com/Pierian-Data?tab=repositories

Date : March 4 2025

#### Create Virtual environment: 
```
python -m venv env  
env\Scripts\activate
pip freeze > requirements.txt
pip3 install -r requirements.txt
```
----------------------------------------------

#### Conda Specific commands

```
conda create --name env_name python=3.6 [for specific version]
python -m django --version
conda create --name myDjangoEnv django
conda info --envs
conda env list (conda activate envname)
conda remove --name ecommerce --all
```
------------------------------------

#### Django Commands  flow
```
django-admin startproject first_project 
python manage.py runserver
python manage.py startapp first_app
```

ADD first_app in INSTALLED_APPS [settings.py]

full Flow
Client → Django URLs → Middleware (pre-processing) → View → Middleware (post-processing) → Response to Client

The name="index" Parameter
    This assigns a name (index) to this URL pattern, making it easier to reference in templates and redirects:
< href="{% url 'index' %}">Home</a>

If the URL changes, you only need to update urlpatterns without changing every reference in your templates.

-------------------
#### Templates and Static files (Join Base dir with static and template)

BASE_DIR = Path(__file__).resolve().parent.parent  
TEMPLATE_DIR=os.path.join(BASE_DIR,"templates")  
STATIC_DIR=os.path.join(BASE_DIR,"static")  

Now add TEMPLATE_DIR in Dirs 


---------------

#### Models (Django level two )
```
python manage.py makemigrations first_app 
python manage.py migrate
```
Now go to admin and register your models
admin.site.register(Webpage)


python manage.py shell (to test our models)
>>> from first_app.models import Topic
>>> print(Topic.objects.all())
<QuerySet []>
>>> t= Topic(top_name = "Social Network")
>>> t.save()
>>> print(Topic.objects.all())
<QuerySet [<Topic: Social Network>]>
>>> quit()

python manage.py createsuperuser  
vimlesh  
vimmu1998 

test  
test  

Now go to admin  
http://127.0.0.1:8000/admin  


Flow 
Model -> Template -> View  
first grab all the data view.py file in index function and now inject it to template and then set in url.py  


---------------------

#### Django Level Three (Forms) 


    def clean(self):  (method is called by itself)
        all_cleaned_data = super().clean() 


----
#### Django Level 4 (Templates inheritance)

app_name = 'basic_app'
urlpatterns = [
    path('relative/',views.relative ,name='relative'),
    path('other/',views.other,name='other') ]

template tagging  -> 
<li>< href="{% url 'basic_app:other'  %}">  relative path </a></li>
info about above code : basic app is coming from app_name and other is coming from name 

'basic_app:other'  dont give space here or you will get error 
<li>< href="{% url 'admin:index' %}"> LINK TO ADMIN</a></li> this will not work unless you migrate 

filter for django templates
{{ username|default:"Guest" }}
{{ "This is a long sentence."|truncatewords:3 }}
{{ vimlesh| upper }}  


-------------------------------------------

#### Django Level 5 (UserAuthentication) Study again

Add this arrays in settings.py   

PASSWORD_HASHERS  
AUTH_PASSWORD_VALIDATORS  

class Meta: 


flow 
models -> form -> admin

----------------



