El objetivo de esta guia es tener un documento de referencia que te permite construir un projecto de Django si necesidad de tener que revisar toda los videos o la documentation.

## 1. Setting Up Django Project
1. Learnig resources
2. Before you Start
3. Inicializar el entorno virtual with [[pipenv]] or [[virtualenv]]
4. Instalar django
	```bash
		pipenv install django 
	```
3. Starting a new project in Django
	```bash
		django-admin startproject djangoproject . 
	```
	When we create the project two files are the most used those are `settings.py` and the `urls.py`. Inside the settings files you will see the global files of the project. 
	
	Django there is two working modes Development and production. When we want to have a detail of the fails during the development of our application we set the variable `DEBUG = True` in case that we already to the deployment of our app  we change the value to False

	Ensure that everything is correct  starting the Django  server with the command: 
		```bash
			py manage.py runserver 
		```
## 2. Create Django Application
  Build your Django Projects allows you to start a project
1. Create a Django app in a project
	Para evidar cualquier contratiempo asegurate que la [[Create Django Application]] se ha generado. El siguiente paso sera crear una aplicaion para nuestro proyecto de Django, eso lo haremos con el siguiente comando: 
	```bash
			py manage.py startapp myapp
	```
2. Install App in Django Project
	Now we need to install the new app in our Django Proyecto. To to this we need to go the Django project folder and open the file `settings.py` Here we need to add the name of our application in the array `INSTALLED_APPS`:
	```python
		INSTALLED_APPS = [
		...
		# apps
		proyectss,
		...
		]
	```   
	Is a good practice separate by comment which apps you create in the installed apps array 
3.  Setting up URLs in your Django project.
	If we plane to write a [[Minimum working page]] we need to follow step 1 & 2.

	First we need to starting tin the Django project file  `urls.py` Inside we will see and array call `urlpatterns`. So to add new path we need to add new element: 
	```python
		import projects.views

		urlpatterns = [
			path('admin/',admin.site.urls),
			#When someone write /projects in our web site,
			#we will send the user the to site views.py from the app (projects.views)
			#and the name of the function to hadle the accion 
			path('projects',projects.views.project, name='projects'),
		]
	```
	Now we need to go  `views.py` inside the app and create the function `project`:
	```python
		def project(request):
			return redner(request, '')
	```
	 In this point if we want to display html file, to do that we need to create a new folder inside the app call `templates\projects` and here create a new html file `projects.html`.  To confirm that everything was set correctly set we can write `<h1>Hello World</h1>`.

	Then Return to the file `views` and inside the function add the path:
	```python
		def project(request):
			# Render use 3 parameter, the original request, the name of template
			# and the empty brackets (barackter are use to pass information from the view
			# to the template)
			# from datetime import datetime
			# return render(request, 'projects/projects.html',{'today':datetime.today()})
 			return render(request, 'projects/projects.html',{})
	```
	Finally go run the command `py manage.py runserver` and open the browser and write the address `127.0.0.1:800/projects`. Django will be responsible to pass the information from template to the interpreter and then to the HTML 
    Django apps and the concept of modularization
	In the app folder we need to create new file `urls.py`
	```python
		from django.urls import path
		from . import views
		
		urlpatterns = [
			path('home', views.home) 
		]
    ```
    Now we need to come back to the `ulr.py` file from project and remove the path `home` and now 
    import the include function
	```python
		from dajngo.urls. import path, include
		from django.contrib import admin	
		urlpatterns = [
			path('admin/', admin.site.urls),
			path('',include('home.urls'))
		]
	```

## 3. Django Built-In User Management
 1. Creating users in Django
	 The admin end point is available when we create the project. So to create a un new user first 
	 we need to run the migrations
	```bash
		py manage.py migrate 
	```
	 Then create the Admin user written the command:  
	 ```powershell
		 py manage.py createsuperuser
	 ``` 
	 Login with the Admin user to access to the Admin Interface
 2. Django admin: Easily visualizing and creating data
     To create a new user we need to select in the Admin Interface  and create a new user
 3. User authentication in two simple steps
	 To use the authentication system from django we need to create a second template call `autentification.html` in the template folder of the app:
	```html
	<html>
		<h1>You Are in a restricted area</h1>
	</html>
	```  
	Now go the `views.py` file and create a new function call `authorized`:
	```python
		from django.contrib.auth.decoratos import login_required

		@login_required(login_url='admin/')
		def authorized(request):
			return render(request,'home/authorized.html',{})
	```
	The next step will be go to the `urls.py` from app and add a new path:
	```python
		urlpatterns = [
			path('home', views.home),
			path('authorized', views.authorized)
		]
	```

## 4. Django and Databases
1. Creating the models in Django
	Models are python classes were we define what we can store in the DB. In the application folder we  will fine a file call `models.py`. For example if we want to store the data for for projects.  So First step is create a class que herede  from `Models` to define the data to be store inside the projects:
	```python
	class Project(models.Model):
		title
		description
		image
		url	
	```
	From Django we need to import the type filed that we need to define our data.
	```python
	from django.db.models.fields import ChartField, URLField
	from django.db.models.fields.files import ImageField
	class Project(models.Model):
		title = CharField(max_length=100)
		description = CharField(max_length=250)
		image = ImageField(upload_to="portfolio/images/")
		url	= URLField(blank= True)
	``` 
	 If we run the application and we see the error `Pilow is not installed` we need to run the command `py -m pip install Pillow` this is a module needed to import images. 
2. Postgress setup for Django
	Inside the project folder in the `settings.py` file we will see the  dictionary `DATABASES` with the configuration used for our project. By default Django use `sqlite3` but if want to update the our project to work with another type like postgress we need update the configuration.   

	In order to have postgress in our computer we need to download. Go to postgresql.org/download. Now with the application there is some setting that we need to set. First ensure that port is 5412 and ensure that `Automatically start server` is check.  Then open the server `postgress=#` and create a new passwords `postgress` and create a database `CREATE DATABASE portfoliodb`
3. Connecting your Django project to Postgres
	```python
		DATABASE ={
			'default':{
				'ENGINE':'django.db.backends.postgresql',
				'NAME':'portfoliodb',
				'USER':'postgres',
				'PASSWORD':'password',
				'HOST':'localhost',
				'PORT':'5432'
			}
		}
	```
4. Make Django migrations and migrate
	The second error that we need to fix is for the message `Your project may not work properly until you apply the migrations ... run py manage.py migrate`. To fix we need to stop the server and run:
	```powershell
	py manage.py makemigrations
	py manage.py migrate
	```
5. Setting up and admin panel in Django
	 Complete the data request, start the server and now go to the path `\admin`. Let go the app folder and open the file `admin.py` here we need to explain that new data model was created and will be updated in the by the admin page. So for this we import the model 
	```python
		#From the file models that is 
		# in the current path
		from .models import Projects

		admin.site.register(Projects).
	```
	 The Next step will update the magic method `__str__` to display the name of the object.  To do this open the `model.py` file and go to the class model.  Inside we need to load the str method:
	```python
		from django.db.models.fields import ChartField, URLField
		from django.db.models.fields.files import ImageField
		
		class Project(models.Model):
			title = CharField(max_length=100)
			description = CharField(max_length=250)
			image = ImageField(upload_to="portfolio/images/")
			url	= URLField(blank= True)

			def __str__(self):
				return self.title
	```
	If we want that admin panel show a specify columns as the attribute for the models  we go to the `admin.py`. Here we create two methods, one to define what value we will display and which not. 
	```python
		#From the file models that is 
		# in the current path
		from .models import Projects

		class ProjectAdmin(admin.ModelAdmin):
			list_display('id', 'title', 'description')

		admin.site.register(Projects, ProjectAdmin).
	```
6. Creating model objects via the admin panel in Django
	 Now we can start the server open the admin panel and we will see that model is loaded. From this  we can create a new object that will be store in the DB. 
7. Pulling Objects from the database in Django
	 To call the data from the models and put those in the html page we need to update the de method  from `view.py` file of the app. 
	```python
			from .models import Proyects

			def project(request):
				proyect = Projects.objects.all() 
				return redner(request, 'projects/projects.html',{'proyect':proyect})	
	```
	 Then we need to indicate to Django inside the .html were puts the DB values. 
	```html
	<h1>Hello World</h1>
	{% for element in proyect.all %}

		{{element.summary}}

	{% endfor%}
	```

## 5 Building Dynamic Webpages
1. Creating dynamic template
	1. Create a new view in the App folder. 
		We can start with the import of model
		```python
		from django.shortcuts import render
		from .models import Notes
		```
	   No create a function call list
	   ```python
		from django.shortcuts import render
		from .models import Notes

		def list(request):
			all_notes = Notes.objects.all()
			return(request,'notes/notes_list.html',{'notes':all_notes})
		```
	2. Create the ulr for the App 
		The next step will be create in the application folder a new file `urls.py`
		```python
		from django.urls import path
		from . import views

		urlpatterns = [
			path('notes', videws.list),
		]
		```
		Then we need to add this path to the project. To do this we jump `urls.py` from project
		```python
		from django.contrib import admin
		from django.urls import path,include

		urlpatterns = [
			...
			path('smart/', include('notes.urls')),
			...
		]
		```
	3. Create Template 
		Then we create the `templates` folder and create the file `notes_lits.html`
		```python
		<html>
			<h1>These are the notes:<h1>
			<ul>
				{% for note in notes %}
					<li>{{note.title}}</li>
				{% endfor %}
			</ul>
		</html>
		```
2. Display content of a single note
	Now in case that our user need a more detail about the project we need to create a new url for a page with more detail in the project
	1. Create another view
		In case that we want to display the detail content of a note we need to create a another view.
	   ```python
			from django.shortcuts import render
			from .models import Notes
	
			def list(request):
				all_notes = Notes.objects.all()
				return(request,'notes/notes_list.html',{'notes':all_notes})
	
			def details(request,pk):
				note = Notes.objects.get(pk=pk)
				return(request,'notes/notes_detail.html',{'note':note})
		```
	2. Create new template
		In the application folder create a new file `detail.html`
		```html
		<html>
			<h1>{{note.title}}</h1>
			<p>{{note.text}}</p>
		</html>
		```
	3. Create the URL
		The URL for this view will be slightly different.  So open the `url.py` file from the application create the path:
		```python
		from django.contrib import admin
		from django.urls import path,include

		urlpatterns = [
			...
			path('smart/', include('notes.urls')),
			path('notes/<int:pk>',views.detail),
			...
		]
		```
		Here in we say that this view will receive a integer value in the variable pk. The problem with this configuration will be with the get method. We are using the get method to request data from data base and this method will through a error if you pass down a private key that doesn't  exist. If we set the global variable `DEBUG=True` a page with `DoesNotExist` will be display when the error is raise. In production the user we will see the error 500, so ensure that we have the correct status error we need to update the error code. Go to the views file and edit the file and import the 'Http404':
		```python
			from django.shortcuts import render
			from .models import Notes
	
			def list(request):
				all_notes = Notes.objects.all()
				return(request,'notes/notes_list.html',{'notes':all_notes})
	
			def details(request,pk):
				try: 
					note = Notes.objects.get(pk=pk)
				except Notes.DoesNotExist:
					raise Http404('Note Does not Exist')
		``` 
3. Introduction to Django class-based views
	Inside Django we can define the concept of *Class-Based Views* in this concept Django handle the view using classes and not views. Most views have a similar pattern and Class-bases views help you create powerful endpoints without too much effort. So lets go back to the views base on function to changes to work with clasess. For example for a Home APP 
	```python
		def home(request):
			return render(request,'home/welcome.html',{'today':datetime.today()})
	```
	For this view we only display a template. So for this we need to use the class-based view TemplateView class. To update the wiew we need to import the class `TemplateView`:
	```python
		from django.views.generic import TemplateView
	```
	 Now create a class call home that inherits from `TemplateViews` and we need to pass the template name:
	```python
		from django.views.generic import TemplateView
		class HomeView(TemplateView):
			template_name = 'home/welcome.html'
			extra_contect = {'today':datetime.today()}
	```
	Then we need to change that we define the ulr. So need to open the url file and pass the class `HomeView` and pass the method `as_view`
	```python
		ulrpatterns = [
			path('home', views.HomeView.as_view()),
			path('authorized', views.authorized)
		]
	```
	Now try the authorized view to do the same. To handle the authentication in the class view we use the mixin clases. Mixin clases provide additional features in this case we are gone to use the class `LoginRequiredMixin`, the only requirement here is before the `TemplateView` add the `LoginReuireMixin`   
	```python
		from django.views.generic import TemplateView
		from django.contrib.auth.mixins import LoginRequireMixin
		
		class HomeView(TemplateView):
			template_name = 'home/welcome.html'
			extra_contect = {'today':datetime.today()}
			
		class AuthorizedView(LoginRequireMixin, TemplateView):
			temaplte_name = 'home/authorized.html'
			login_url = '/admin'
	```
	Finally we can fix the url again:
	```python
		ulrpatterns = [
			path('home', views.HomeView.as_view()),
			path('authorized', views.AuthorizedView.as_view())
		]
	``` 
4. A bit more on class-based views
	Return the the example app notes. Here we display list of element for this example using the class view. Import the class `ListView`:
	```python
		from django.views.generic import ListView
		class NoteListView(ListView):
			model = Notes
			#Context name by defualt is object so we need to change to notes.
			context_object_name = 'notes'
			template_name = "notes/notes_list.html"
	```
	Go the `urls.py` to change update the paths:
	```python
		 from django.urls import path
		 from . import views

		urlpatterns = [
			path('notes', views.NotesListView.as_view()),
			path('notes/<int:pk>',views.detail)
		]
	```
	Finally change the endpoint. To this we need to import the `DetailView`. In this case the detail view do no need the exception handle for a element that is not defined in the Model, the class already handle this behavior.
	```python
		from django.views.generic import DetailView, ListView
		
		class NoteListView(ListView):
			model = Notes
			#Context name by defualt is object so we need to change to notes.
			context_object_name = 'notes'
			template_name = "notes/notes_list.html"
			
		class NotesDetailView(DetailView):
			model = Notes
			contect_object_name = 'note'
	```
	Change the ulr to try this update: 
	```python
		from django.urls import path
		from . import views

		urlpatterns = [
			path('notes', views.NotesListView.as_view()),
			path('notes/<int:pk>',views.NodetesDetailView.as_view())
		]		
	```
## 6. Designing Your Django Project
1. Bootstrap overview and installation
	 We go to Bootstrap and we need to use the template [Album](https://getbootstrap.com/docs/5.0/examples/album/) To take the code we use the right click and 
	 selected view source code. When the code is display a new window copy all the code. 

	 Then we need to jumb to the quick start guide and copy the link to css and the Js to have a fully format 
	 complete
2. Page Layout and Templates in Django
	1. Remove Frames
	2. Header
	3. Footer
3. Adding static image to your Django project
	1. Adding Static Files from App to Project.
		1. Add a picture to our website
		   Inside the app folder we will create a folder call `static`.  Then open the file `settings.py` and go to the `STATIC_URL = '/static/` and we need to indicate were we store static:
		  ```python
			  STATIC_URL = '/static/'
			  STATIC_ROOT = os.path.join(BASE_DIR,'static')
		   ```
		 Now we need to jump to application folder and edit the `urls.py` file: 
		  ```python
			 from django.conf import settings 
			 from django.conf.urls.static import static
	    	```
	     To the urlpatterns we need to specify that paths and we want to use as a static files. To let Django Know were our files are and where are located
		 ```python
			urlpatterns = [
				path('admin/',admin.site.urls),
				path('',jobs.view.homepage, name='home'),
			]+ static(settings.STATIC_URL, document_root=settings.STATIC_ROOT) 
		   ```
        2. Collecstatic in Django
			Ounce's that we create our static folder we need to join all the files that are static in Django, to this we go to the prompt and write the following command:
			```bash
			py manage.py collectstatic
			```
			Now we need to the html file and add `{% load static %}` in the html file. After the main contact we will add the following line:
			```html
				  </p>
		            <img src="{% static 'Picture_Of_Me.JPG' %}"></img>
		          </div>
			```
	    3. Bootstrap as a static asset in Django
		We plan to save the extra file from as a static to serve in our local server, so after download those files we need to move again with the command `py manage.py collecstatic` and now we need to go in the html files and reference those in to the local files.	
	    4. Finishing touches  in Django Design
		To display the images from the db go to `settings.py` and updata the medira ulr and root:
		```python
		MEDIA_URL = 'media/'
		MEDIA_ROOT = BASE_DIR
		```
		And now we need to update our `urls.py` 
		```python
			urlpatterns = [
				path('admin/',admin.site.urls),
				path('',jobs.view.homepage, name='home'),
			] 
			urlpatterns += static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
			urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT) 
		```
		Now in he html file we need to indicate where is the file so we need to write:
		```html
		<img class="card-img-top", src="{{elements.image.url}}">
		```
	2. Create Global `static` folder to store files 
		1. Create a folder `static` in the root folder of the project. Here we plan to store all the static files.
		2. Now  we need to tell Django that this is the folder it need to look into when searching for a static files. To do that open the project folder and edit the file `settings.py` adding: 
		 ```python
			STATIC_URL = 'static/'
			STACIFILES_DIRS = [
				BASE_DIR / 'static',
			]
		   ```
		3. Come back to `static` and create another folder call `css`. Inside create a file call `style.css`:
		 ```css
			 .note-li{
				 color: red;
			 }
		  ```
		4. Now we need to ensure that Django reconaice this file. First we need to open our file `note_list.html` and update let it know Django were that we need to use a static file: 
			```python
				{% load static %}
				<html>
					<head>
						<link rel="stylesheet" type="text/css" href="{% static 'css/style.css' %}">
					</head>
					<h1>These are the notes:</h1>
					<ul>
						{% for note in notes %}
	
							<li class="note-li">{{note.title}}</li> 
					
						{% endfor %}
					</ul>
				</html>
			```
4. How to Set up a base HTML for every Django Template
   To avoid update every css file in our app one option that Django provide is create a base template with the css include. To do this inside the static folder we need to  create another folder call `template` and here we can create a normal file call  `base.html`
	  ```html
		  {% load static %}
		  <html>
			  <head>
				  <link rel="stylesheet" type="text/css" href="{% static 'css/style.css' %}">
			  </head>
			  <body>
				  {% block content %}
				  {% endblock %}
			  </body>
		  </html>
	  ```
	Now go to the `node_list.html` file and edit file in this way to let the Django know that this page will use a base temaplte:
	```html
		{% extends "base.html" %}
		{% block content %}
			<h1>These are the notes:<h1>
			<ul>
				{% for note in notes %}
					<li>{{note.title}}</li>
				{% endfor %}
			</ul>
		{% endblock %}
	```
	Finally mode to settings again but now update the list `TEMPLATES`:
	```python
		TEMPLATES = [
			'BACKEND': django.template.backends.django.DjangoTemapltes,
			'DIR':[
				BASE_DIR/ 'static/Templates'
			],
			'APP_DIRS':True,
			'OPTIONS':{
				'context_processors':[
					'django.template.context_processors.debug',
					'django.template.context_processors.request',
					'django.contrib.auth.contect_processor.auth',
					'django.contrib.messages.context_processors.messages'
				],
			}
		]
	```
## 7. Details in Django
1. Connecting URLS and templates in Django
	Open the project `url.py` and add new path. In this case we the path will be `project/<int:job_id>`. When this ulr is request we call the function `projects.views.detail` and for this view will assign the name `detail`:
	```python
	path('projects/<int:project_id>')
	```
	 Now we need to jump to the application folder ad open the `views.py` file and edit to add the function detail. And as parameter of the function we will pass the variable `project_id`
	```python
		def detail(request, project_id):
			list_projects = Project.objects
			print(f"Page deail display for project id: {project_id}\n")
			return render(request, 'projects/home.html',{'projects':list_projects})
	```
2. Creating views in Django
	Now we need to call the function `get_object_or_404` this function let us to raise a error in case that we don't found a element request. 
	```python
		from django.shortcuts import render, get_object_or_404
	```
	With this function we need to create new variable inside the function and declare that the value returned by the function `get_object_or_404` will be assign to the variable and to this function we will pass the the Class models and the primary key:
	```python
		from django.shortcuts import render, get_object_or_404

		def detail(request, project_id):
			project_detail = get_object_or_404(Projects, pk=project_id)
			return render(request, 'projects/home.html',{'projects':list_projects})
	```
	Every model inside of the database has what's call a primary key is essentially a unique identifier to say this is a project number. If you remove a element in the DB the primary key will not be updated and this primary key will not in the DB.
	
	Now is time to go in the templates and crate a `detail.html` file. Inside we only need to create the call of the summary:
	```html
		{{project.summary}}
	``` 
	 Return to the `views.py` file and update the function detail as follow: 
	```python
		from django.shortcuts import render, get_object_or_404

		def detail(request, project_id):
			project_detail = get_object_or_404(Projects, pk=project_id)
			return render(request, 'projects/detail.html',{'project':project_detail})
	```
3. Designing Object detail views
4. URL path with parameters
	You're going to use the double curly brackets anytime you're referencing information that has been passed to the HTML template. Now in the home page is not possible to access directly from the card. So we need to add a link to ensure that when the use select one cart the page go to the detail html that match the to info description. To reach our goal we need to select the `projects.html` file and update the links: 
	```html
		<div class="album py-5 bg-light">
	        <div class="container">
	          <div class="row row-cols-1 row-cols-sm-2 row-cols-md-3 g-3">
	            {% for element in projects.all%}

		            <div class="col">
		              
		              <a href="{% url 'detail' element.id %}">

			              <div class="card shadow-sm">
				              <img class="card-img-top" src="{{element.image.url}}">
							  <div class="card-body">
				                  <p class="card-text">{{element.description}}.</p>
			                  </div>
			              </div>
			          </a>
		            </div>
	            {% endfor %}
		      </div>
		    </div>
		 </div>
	```
