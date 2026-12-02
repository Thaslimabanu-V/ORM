# Ex02 Django ORM Web Application
# Date:02.12.26
# AIM
To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 Orders

# PROGRAM

```
from django.contrib import admin




class zomatoAdmin(admin.ModelAdmin):
    list_display =(
        'phonenumber',
        'date',
        'paynenttype',
        'foodtype',
        'restaurantname',
        'address',
        'location',
    )


    admin.site.register(zomato,zomatoAdmin)
```
```
from django.db import models
from django.contrib import admin

class zomato(models.model):
    phonenumber = models.charField(max_length=15)
    date = models.DataField()
    paymenttype = models.charField(max_length=50)
    foodtype = models.charField(max_length=100)
    restaurantname = models.charField(max_length=100)
    address = models.charField(max_length=255)
    location = models.charField(max_length=100)

    ````    
# OUTPUT

<<<<<<< HEAD
![alt text](<ex 2.jpeg>)
=======




[![alt text](<../../ex 2.jpeg>)](https://github.com/Thaslimabanu-V/ORM/blob/main/ex%202.jpeg)
>>>>>>> f0732d2186f3ca75bef9201493a6360db3cccfa5


# RESULT
Thus the program for creating a database using ORM hass been executed successfully
