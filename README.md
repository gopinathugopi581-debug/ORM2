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
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
```
models.py
from django.db import models
from django.contrib import admin
class vehicle_DB(models.Model):
    Number_plate=models.CharField(max_length=15,primary_key=True)
    Issues=models.TextField()
    Name=models.CharField(max_length=10)
    Mobile_no=models.IntegerField()
    Address=models.TextField()
    Date=models.DateField()
    Day=models.CharField(max_length=15)
class vehicle_DBAdmin(admin.ModelAdmin):
    list_display=["Number_plate","Issues","Name","Mobile_no","Address","Date","Day"]
    

admin.py
from django.contrib import admin
from .models import vehicle_DB,vehicle_DBAdmin
```

## OUTPUT:
Name:Gopinath n

Ref no:26007691

<img width="1087" height="575" alt="image" src="https://github.com/user-attachments/assets/68e3c15b-e26b-437f-8a09-3f30c6cb16b1" />





## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
