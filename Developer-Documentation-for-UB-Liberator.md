Developer Documentation for UB Liberator

Required Downloads to Work On Project (Steps to follow):

Python
Pip
Pycharm
PostgreSQL
Django
Bcrypt

Django Installation Tutorial

Walking through this tutorial will help guide very well through some initial setup required to work on this project, UB Liberator. 

VERY ROUGH OVERVIEW
Installing Python (Should come with Pip)
Python as PATH
Use command “$pip install Django”


Must download and run the professional version of Pycharm (Students can get for free or extend free use)
Download PostgreSQL, create a database and user-

1.	Download and install postgres for your OS here.
2.	Enter the Postgres Shell (psql).
3.	CREATE DATABASE cse442project; will create our db.
4.	CREATE USER cse442 WITH PASSWORD cse442'; will create a user for our database.
5.	GRANT ALL PRIVILEGES ON DATABASE cse442project TO cse442; GRANT ALL PRIVILEGES ON SCHEMA public TO cse442; will grant the necessary permissions to our user.


Connect the PostgreSQL server to Pycharm, update drivers. 
Run command in pycharm terminal 
“$python manage.py makemigrations”
“$python manage.py migrate”
“$python manage.py runserver”

Open browser to address showed in Pycharm terminal.
Make sure to create an account first.
