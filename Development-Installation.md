### Ubuntu 14.04

Check that your current python version is 2.7.x

    $ python --version
    Python 2.7.6

You'll need a git client, the python pip installer, python headers, and a rabbitmq server. If your package manager doesn't already, be sure to enable the rabbitmq server to start at system boot:

    $ sudo apt-get install git sqlite3 python-pip python-dev rabbitmq-server
    ...
    $ sudo update-rc.d rabbitmq-server defaults
     System start/stop links for /etc/init.d/reabbitmq-server already exists.

Using pip, install django, celery and the celery module for django:

    $ sudo pip install django celery django-celery

Check the version numbers of the installed python modules

    $ python
    Python 2.7.6 (default, Mar 22 2014, 22:59:56)
    [GCC 4.8.2] on linux2
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import django
    >>> django.VERSION
    (1, 7, 4, 'final', 0)
    >>> import celery
    >>> celery.VERSION
    version_info_t(major=3, minor=1, micro=17, releaselevel='', serial='')

Clone the cyber security scoring engine framework

    $ git clone https://github.com/bplower/cssef.git
    $ cd cssef

Prepare the engine for use. Sync the database without creating an admin account, create a custom admin, start the django celery daemon, and then start the web server on a nonprivileged port:

    $ echo 'no' | python manage.py syncdb
    $ ./create_admin admin admin
    $ python manage.py celeryd &
    $ python manage.py runserver 0.0.0.0:8080

    
### CentOS 6.5
