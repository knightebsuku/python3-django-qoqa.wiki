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
    *env
    *fruit

The env directory houses all the virtual environment files.
* env
... bin
... lib
... etc......




## Building the Django Project
```
$qoqa --build <version>
```
The above command will generate the required files needed to begin the release process
If its the first time running the command it will generate the following files








