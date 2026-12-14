# URLs

Url paths are configured at two levels
- Project level
- App level

## Project level URLs
We use the `include` method to load **app** level urls
```python
#`myProject/urls.py`
from django.contrib import admin
from django.urls import path, include 

urlpatterns = [
	path('admin/', admin.site.urls),
	path('', include('fileUploader.url'))
]
```

## App level URLs
These will call a view function given a specific url path
```python
#myApp_1/urls.py
from django.urls import path
from . import views

urlpatterns = [
	path("", views.index),
	path("about", view.about),
	path("contact", view.contact)
]
```

### Dynamic URLs
In the example bellow `<tab>` is a place holder. When set this way, Django will pass any path as an argument of the **view** function
```python
#myApp_1/urls.py
from django.urls import path
from . import views

urlpatterns = [
	path("", views.index),
	path("<tab>", views.myViewFunction),
]

```

## Path converters
`int: `and `str:` are path converters. In the example below, a path of http://localhost:8000/example will trigger the second path in the list because `/example` can only be a **string**.
A path of http://localhost:8000/1 on the other hand, will trigger the first path in the list because `1` can be converted into an **integer**. 
Bare in mind the order in which the paths are declared matters; If we swapped the order of the `urlpatterns` list, the `<int:tab>` path would never trigger because all urls are **strings**
```python
#myApp_1/urls.py
from django.urls import path
from . import views

urlpatterns = [
	path("<int:tab>," view.anotherViewFunction)
	path("<str:tab>", view.yetAnotherViewFunction),
]
```