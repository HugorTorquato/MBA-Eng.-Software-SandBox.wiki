## Infraestructure
1. Make sure docker is installed and the image is configured to run python
2. Open the VS terminal, build, and start the docker
3. Open the "attache shell" for the container created
4. Create a venv to install DJANGO  
 `source -m venv ./venv`
5. Install DJANGO
`pip install django`
`pip freeze > requirements.txt`
6. Create a DJANGO project
`DJANGO-admin startproject <NAME> .`
7. Test if it worked
`python manage.py runserver 0.0.0.0:<Port>`
8. Add the localhost in the settings.py file
`/<NAME>/settings.py receives ALLOWED_HOSTS = ['localhost']`

## Development
1. Include the desired Models to be used in the application
`python manage.py startapp <APPNAME>`
2. Define a class specifying the model just created
`/Source/Code/Model/Stock/Models.py'
3. Make the changes in the database structure (locally)
`python manage.py makemigrations`
4. Push this changes to the database
`python manage.py migrate`
5. Create a superuser to access the application admin page (It'll ask the password later on )
`python manage.py createsuperuser --username <USER>`
6. Include the new mode class into the admin panel updating /STOCK/admin.py

## Unittests
1. Run them with `./manage.py test`