# Ex02 Django ORM Web Application
## Date:03-12-2026 

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin using localhost and create details for 10 entries


## PROGRAM
```

models.py

from django.db import models
from django.contrib import admin
# Create your models here.
class  Car(models.Model):
    name = models.CharField(max_length=100)
    model = models.CharField(max_length=100)
    year = models.IntegerField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
class CarAdmin(admin.ModelAdmin):
    list_display = ('name', 'model', 'year', 'price')


admin.py

from django.contrib import admin
from .models import Car,CarAdmin

admin.site.register(Car, CarAdmin)
# Register your models here.
```

## OUTPUT:
Name:Gopinath n

Ref no:26007691

<img width="1087" height="575" alt="image" src="https://github.com/user-attachments/assets/68e3c15b-e26b-437f-8a09-3f30c6cb16b1" />





## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
