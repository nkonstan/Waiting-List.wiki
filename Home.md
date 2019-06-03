Welcome to the Waiting-List wiki! This project involves creating a waiting list with the Django Python framework. All code is edited in PyCharm.

To deploy the code, one must first install Python, Django and SQLite3. 

Django sets up an SQLite3 database when DATABASE_ENGINE and DATABASE_NAME are specified in settings.py

To add model data from the code to the database, use **python manage.py makemigrations waitinglist** to make the model to database migrations and use **python manage.py migrate** to apply model data to the database. 

In order to view the waiting list in http://localhost:8000/waitinglist/: use *python manage.py runserver*

In order to use the login interface, use **python manage.py createsuperuser** and follow the instructions. You will then be able to login on http://localhost:8000/waitinglist/

In order to view the entries on the admin page, go to http://localhost:8000/admin/waitinglist/

**To-Do:**
1. Make user log-in more secure.
2. Change entries order from alphabetical to date added.