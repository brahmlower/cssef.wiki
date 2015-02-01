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

CentOS 6.5 by default only ships with python 2.6.x, so we need to compile python 2.7.x from source, as well as the accompanying version of pip. Instructions for building python and pip have been taken from [bicofino.io](http://bicofino.io/blog/2014/01/16/installing-python-2-dot-7-6-on-centos-6-dot-5/).

    $ yum groupinstall -y 'development tools'
    $ yum install -y zlib-devel bzip2-devel openssl-devel xz-libs wget git rabbitmq-server

Get the python 2.7.9 source, untar it, compile it, and install it. After recreating the symbolic link, log out, then back in (unsure if you can source .bashrc instead).

    $ wget http://www.python.org/ftp/python/2.7.9/Python-2.7.9.tar.xz
    ...
    $ xz -d Python-2.7.9.tar.xz
    $ tar -xf Python-2.7.9.tar
    $ cd Python-2.7.9
    $ ./configure --prefix=/usr/local
    ...
    $ make
    ...
    $ make install
    ...
    $ unlink /usr/local/bin/python
    $ ln -s /usr/local/bin/python2.7 /usr/local/bin/python

Be sure that python is actually python 2.7.9, and not 2.6.6:

    $ python --version
    Python 2.7.9

To install pip, we have to install setuptools, then install pip using setuptools.

    $ wget https://pypi.python.org/packages/source/s/setuptools/setuptools-1.4.2.tar.gz
    $ tar -xvf setuptools-1.4.2.tar.gz
    $ cd setuptools-1.4.2
    $ python setup.py install
    ...

Now download and run the installer for pip, and verify that it's using python 2.7.x:

    $ curl https://raw.githubusercontent.com/pypa/pip/master/contrib/get-pip.py | python -
    ...
    Successfully installed pip-6.0.7
    $ which pip
    pip 6.0.7 from /usr/local/lib/python2.7/site-packages (python 2.7)

We can now get the python packages for CSSEF:

    $ pip install django celery django-celery
    ...
    Successfully installed amqp-1.4.6 anyjson-0.3.3 billiard-3.3.0.19 celery-3.1.17 django-1.7.4 django-celery-3.1.16 kombu-3.0.24 pytz-2014.10

Clone the scoring engine framework:

    $ git clone https://github.com/bplower/cssef.git
    $ cd cssef

Prepare the engine for use. Sync the database without creating an admin account, create a custom admin, start the django celery daemon, and then start the web server on a nonprivileged port:

    $ echo 'no' | python manage.py syncdb
    $ ./create_admin admin admin
    $ python manage.py celeryd &
    $ python manage.py runserver 0.0.0.0:8080