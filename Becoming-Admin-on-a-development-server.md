Some aspects of the AmpliconRepository server require user accounts that have elevated privileges.  This might be to edit text on some pages, or to be able to set the 'featured' status of projects.  We use the built in [Django authentication](https://docs.djangoproject.com/en/4.2/topics/auth/default/) groups of superusers and staff for this purpose.  Superusers can designate other users as 'staff' from the Django admin pages.  Staff have access to the in-application admin menu.

1. Creating a superuser account. [https://www.geeksforgeeks.org/how-to-create-superuser-in-django/](https://www.geeksforgeeks.org/how-to-create-superuser-in-django/).

 `python manage.py createsuperuser`


2. Make a user 'staff' so that they can set featured projects etc.  As a superuser, go to [https://dev.ampliconrepository.org/admin/](https://dev.ampliconrepository.org/admin/) ad click the 'is staff' checkbox next to a user name.
