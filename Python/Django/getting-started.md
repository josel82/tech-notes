# DJANGO

## Create a Django project

- Start by creating a directory for the new project.
- Navigate to the directory
- Install Django inside virtual environment
- Start project

```bash
mkdir ~/myNewProject

cd ~/myNewProJect

# pip3 install pipenv in case is not already installed
pipenv install django

# Activate the virtual environment
pipenv shell
# the 'exit' command will deactivate the virtual environment

# Start project
django-admin startproject myNewProject .
```



## Start the development server

```bash
python manage.py runserver <port>
# Optionally you can specify the port number, 
# otherwise the server will run on port 8000 by default
```

## Create a new app

```bash
python manage.py startapp myNewApp
```


### Register app into your project

Append the name of your newly created app to the `INSTALLED_APPS` list inside `settings.py` 
```python
INSTALLED_APPS = [
'django.contrib.admin',
'django.contrib.auth',
'django.contrib.contenttypes',
'django.contrib.sessions',
'django.contrib.messages',
'django.contrib.staticfiles',
'myNewApp'
]
```


## VS Code configuration
### Set Python interpreter in VS Code

Under View > Command Palette > Python: Select Interpreter, select the path of the python interpreter in the project’s virtual environment

### VS Code settings for Django

`.vscode/settings.json`

```json
{
    "python.languageServer": "Pylance",
    "files.associations": {
        "**/*.html": "html",
        "**/templates/**/*.html": "django-html",
        "**/templates/**/*": "django-txt",
        "**/requirements{/**,*).{txt,in}": "pip-requirements",
    },
    "emmet.includeLanguages": {
        "django-html": "html"
    }
}
```