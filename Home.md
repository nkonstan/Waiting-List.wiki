Welcome to the Waiting-List wiki! This project involves creating a waiting list with the Django Python framework. All code is edited in PyCharm.

To deploy the code, one must first install Python and Django. 

Django sets up an SQLite3 database when the following code is added to settings.py:
`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.db.backends.sqlite3',`
        `'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),`
    `}`
`}`

**To-Do:**
1. Create secure user log-in.