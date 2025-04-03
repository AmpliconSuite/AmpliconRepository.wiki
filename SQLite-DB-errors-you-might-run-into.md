Common errors: 
* You've made changes to models.py & forgot to make migrations
* You're running a caper.sqlite3 db file from another version of AmpRepo, and it is resulting in "something" not found errors in the Sqlite database.

If you run into these SQLite db errors (model/schema mismatch -- defined in models.py):
* Copy the caper.sqlite3 file from the ec2 instance or the docker image it's running in to your local env
* Make sure you have the latest version of AmpRepo, and do `python manage.py makemigrations`, then `python manage.py sqlmigrate`
    * https://docs.djangoproject.com/en/5.1/topics/migrations/
    * the `sqlmigrate` generates the sql command that actually does the "migration" in the caper.sqlite3 file, which is creating new tables or adding columns to tables. Copy this sql command in case `migrate` fails and you have to do this manually. 
* Run `python manage.py migrate` to apply the migrations. 
* When you go to start up the server again and it results in an error relating to the sqlite db file, open up a sqlite viewer and load the caper.sqlite3 db file in, then execute the sql command from the previous `python manage.py sqlmigrate`, save changes, exit, and try starting the server again. 


Notes: 
* Every data model in "model.py" should have it's own table in caper.sqlite3 db file. 
    * Missing a table may result in `*model* not found` errors. 
