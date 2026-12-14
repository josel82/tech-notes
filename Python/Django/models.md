## Models

```python
from django.db import models

#Example of a model Class 
class Book(models.Model):
    title = models.CharField(max_length=50)
    rating = models.IntegerField()

    def __str__(self):
        return f"{self.title} ({self.rating})"
```

### Connecting your app with the sqllite database

```bash
python manage.py makemigrations
```

```bash
python manage.py migrate
```

### Interactive Python shell within project

```bash
python manage.py shell
```

### Saving data to the database (Example from the terminal)

```bash
python manage.py shell
>>> from book_outlet.models import Book
>>> how_to_make_friends = Book(title="How to Win Friends and Influence People", rating=5)
>>> how_to_make_friends.save()
>>> wild_courage = Book(title="Wild Courage", rating=4)
>>> wild_courage.save()
>>> Book.objects.all()
<QuerySet [<Book: How to Win Friends and Influence People (5)>, <Book: Wild Courage (4)>]>
```

Another way of adding data to the database

```bash
>>> Book.objects.create(title="Wild Courage", rating=5, author="Jenny Wood", is_bestselling=True)
```

### Updating data

```bash
python manage.py shell
>>> from book_outlet.models import Book
>>> how_to_win_friends = Book.objects.all()[0]
>>> how_to_win_friends.author = "Dale Carnegie"
>>> how_to_win_friends.is_bestselling = True
>>> how_to_win_friends.save()
>>> wild_courage = Book.objects.all()[1]
>>> wild_courage.author = "Jenny Wood"
>>> wild_courage.is_bestselling = True
>>> how_to_win_friends.author
'Dale Carnegie'
>>> wild_courage.author
'Jenny Wood'
```

### Deleting data

```bash
python manage.py shell
>>> from book_outlet.models import Book
>>> wild_courage = Book.objects.all()[1]
>>> wild_courage.delete()
(1, {'book_outlet.Book': 1})
>>> Book.objects.all()
<QuerySet [<Book: How to Win Friends and Influence People (5)>]>
>>> 
```

### Accessing data

```bash
>>> Book.objects.get(id=1)
<Book: How to Win Friends and Influence People (5)>
>>> Book.objects.get(title="Where the Crawdads Sing")
<Book: Where the Crawdads Sing (4)>
```

the get method must be used if the criteria used to identify the data entry is unique, otherwise it throws an error

```bash
>>> Book.objects.get(is_bestselling=True)
Traceback (most recent call last):
  File "/Library/Frameworks/Python.framework/Versions/3.12/lib/python3.12/code.py", line 90, in runcode
    exec(code, self.locals)
  File "<console>", line 1, in <module>
  File "/Users/josepadilla/.local/share/virtualenvs/book_store-mG5kTR-a/lib/python3.12/site-packages/django/db/models/manager.py", line 87, in manager_method
    return getattr(self.get_queryset(), name)(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/josepadilla/.local/share/virtualenvs/book_store-mG5kTR-a/lib/python3.12/site-packages/django/db/models/query.py", line 638, in get
    raise self.model.MultipleObjectsReturned(
book_outlet.models.Book.MultipleObjectsReturned: get() returned more than one Book -- it returned 5!
```

**filter** method

```bash
>>> Book.objects.filter(is_bestselling=True)
<QuerySet [<Book: How to Win Friends and Influence People (5)>, <Book: Wild Courage (5)>, <Book: The Midnight Library (5)>, <Book: Project Hail Mary (5)>, <Book: Where the Crawdads Sing (4)>]>
>>> Book.objects.filter(rating=5)
<QuerySet [<Book: How to Win Friends and Influence People (5)>, <Book: Wild Courage (5)>, <Book: The Midnight Library (5)>, <Book: Project Hail Mary (5)>]>
>>> Book.objects.filter(rating=2)
<QuerySet []>
>>> Book.objects.filter(rating=4)
<QuerySet [<Book: Where the Crawdads Sing (4)>, <Book: Circe (4)>]>
```

### Creating a Super User

```bash
python manage.py createsuperuser
```