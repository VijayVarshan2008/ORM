# Ex02 Django ORM Web Application
## Date: 14/12/2026

## AIM
To develop a Django Application to store and retrieve data from a Course Registration database using Object Relational Mapping (ORM).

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

models.py
```

from django.db import models

class CourseRegistration(models.Model):
    registration_id = models.AutoField(primary_key=True)
    student_name = models.CharField(max_length=100)
    register_number = models.CharField(max_length=20)
    email = models.EmailField()
    course_name = models.CharField(max_length=100)
    department = models.CharField(max_length=100)
    semester = models.IntegerField()

    class Meta:
        db_table = 'course_registration'

    def __str__(self):
        return self.student_name

```

admin.py
```
from django.contrib import admin
from .models import CourseRegistration

admin.site.register(CourseRegistration)
```



## OUTPUT
<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/5e18111f-39a5-42bc-991a-3940c217fdb8" />
<img width="1917" height="861" alt="image" src="https://github.com/user-attachments/assets/e06c6c41-1aa0-4f28-bc6b-1e6cf511edd2" />
<img width="1917" height="862" alt="image" src="https://github.com/user-attachments/assets/06c950ee-4981-44f4-94f0-e85906776135" />
<img width="1917" height="866" alt="image" src="https://github.com/user-attachments/assets/36e89923-659e-4d6e-920e-ce7ba2a1e2a6" />






## RESULT
Thus the program to store and retrieve data from a Course Registration database using Object Relational Mapping (ORM).
