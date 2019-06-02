Welcome to the Waiting-List wiki! This project involves creating a waiting list with the Django Python framework. All code is edited in PyCharm.

To deploy the code, one must first install Python, Django and SQLite3. 

Django sets up an SQLite3 database when DATABASE_ENGINE and DATABASE_NAME are specified in settings.py

To add model data from the code to the database, use **python manage.py makemigrations** to make the model to database migrations and use **python manage.py migrate** to apply model data to the database.

**To-Do:**
1. Make user log-in more secure.
2. Change entries order from alphabetical to date added.