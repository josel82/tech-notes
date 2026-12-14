# Templates

## Setup templates

To be able to use templates, we need to tell Django where to find them; We do this in the `settings.py` file.
```python
TEMPLATES = [
	{
		'BACKEND': 'django.template.backends.django.DjangoTemplates',
		'DIRS': [],
		'APP_DIRS': True,
		'OPTIONS': {
			'context_processors': [
			'django.template.context_processors.request',
			'django.contrib.auth.context_processors.auth',
			'django.contrib.messages.context_processors.messages',
			],
		},
	},
]
```

By default, Django will look for templates in our app directories. We just need to create a directory named "templates" inside the app's directory and place our templates in there.
Django best practices recommend having the following directory arrangement:
`myApp_1/templates/myApp_1/template_name.html`
This ensures that there aren't name conflicts in larger projects with several apps.

If you desire to override Django's default template lookup, you can do so by setting the `'APP_DIRS'` key to `False`. You will then have to specify the location of your template in the `'DIRS'` list:
```
#e.g. templates are located in the parent directory
'DIRS': [ BASE_DIR / templates ],
```


In Django, Templates use DTL (Django Template Language)
[Django Templates - Documentation](https://docs.djangoproject.com/en/6.0/topics/templates)
## Variables
Variables can be passed from the view function to the template with the context argument; Refer to [[views]]. These variables can be referenced as the keys of the "context" dictionary 

```python
#myApp_1/views.py
from django.shortcuts import render

def index(request):
	message = "This works"
	return render(request,
		"myApp_1/index.html",
		context={"message": message}) # <- Context dictionary
```

```django
<!-- myApp_1/templates/myApp_1/index.html -->
<p>{{ message }}</p>
```

## Loops and URLs
```django
<ul>
{% for book in books %}
	<li><a href={% url 'some-url-name' book %}>{{ book }}</a></li>
{% endfor %}
</ul>
```