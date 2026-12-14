# Views

Views are where the business logic of a path is. They live in the app's directory.
The view in the example below, renders a **html** template and passes a "context" dictionary, that can be used to populate the template dynamically
```python
#myApp_1/views.py
from django.shortcuts import render

def index(request):
	message = "This works"
	return render(request,
		"myApp_1/index.html",
		context={"message": message})
```

