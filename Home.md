# Welcome to the python3-qoqa-django wiki!

I created this project as a way for me to quickly setup new Django projects and to deploy these projects.

We'll go through the usage of qoqa-django by creating a full project and packaging it

## Creating a new Project
To create a new Django project the following command is used
```
$qoqa --new fruit
```
The above command will launch an interactive session asking the following questions
- [qoqa] Development Database[sqlite3]: 
- [qoqa] Production Database[sqlite3]:

_At this current state only sqlite3 and postgresql are supported_

After the interactive session, qoqa will begin to download some packages from pip mainly

* Django
* Whitenoise
* Gunicorn
* Django-debug-toolbar

A directory with the following file structure will be created.


This will create a directory with the following sub-directories
* fruit
    * env
    * fruit

The env directory houses all the virtual environment files.
* env
    * bin
    * lib
    * etc......

The fruit subdirectory will contain the traditional django project structure with some addition files
* fruit
    * fruit
    * fruit.cfg
    * __init__.py
    * manage.py
    * production.cfg

The fruit.cfg file will contain some variable that will be used by django's settings.py file
This is an example as to how the fruit.cfg file will look
```
[STATUS]
production = False

[SECRET_KEY]
value = "$2[Qt8a_|j+kqF-2kdbn8ii4qn)?n8\gSXr$jHA)E[ga2]`uX

[DEVELOPMENT_DATABASE]
name = development_db.sqlite3
database = sqlite3

[ALLOWED_HOSTS]
hosts = 127.0.0.1,localhost
```
The production.cfg file looks somewhat similar to the fruit.cfg file.

```
[STATUS]
production = True

[SECRET_KEY]
value = E:[om!Q(9*py1w=hm}"8m0>F)Pl(JqtU{4NFC7\lby2I14/&PP

[PRODUCTION_DATABASE]
name = production_db.sqlite3
database = sqlite3

[ALLOWED_HOSTS]
hosts = 127.0.0.1,localhost
```
When the django project gets placed in a production environment, the production.cfg will will be renamed to fruit.cfg
since that is what the fruit/settings.py file will be looking for.


So lets create a couple of django applications via the manage.py file (Dont forget to activate your virtual environment)
```
./manage.py startapp apple
./manage.py startapp banana
```
So now we have the following directory structure
* fruit
    * apple
    * banana
    * fruit
    * fruit.cfg
    * manage.py
    * production.cfg

So now we can continue on developing our project.

## Building the Django Project
So now you are ready to build and release your django project.

First we'll need create a `requirements.txt` file

```
$pip freeze > requirements.txt
```
This command needs to be run in the same directory as the projects env directory

```
$qoqa --build 0.1.0
```
This command needs to be run in the same directory as the env directory

The above command will generate the required files needed to begin the release process.

If it's the first time running the command it will generate the following files.
* fruit
    * debian
    * env
    * fruit
    * MANIFEST.in
    * requirements.txt
    * setup.py

### Debian directory
The debian directory contains the following files
* changelog
* compat
* control
* fruit.service
* postinst
* rules

* Changelog file -  contains documentation about all the changes made to the package
* compat file -  sets he compatibility level of the project
* control file -  contains details about the project eg: Descriptions, dependencies etc
* fruit.service file - This is a systemd unit that will run the django project as a service
* posint file - 













