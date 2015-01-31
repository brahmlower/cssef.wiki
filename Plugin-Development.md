Necessary imports for integrating into the django project:

    import os
    os.environ['DJANGO_SETTINGS_MODULE'] = 'cssefwebfront.settings'
    from django.conf import settings

Imports required for being a scoring module are as follows:

    from cssefwebfront.models import Score
    from cssefwebfront.ScoringUtils import Plugin
    from cssefwebfront.ScoringUtils import PluginTest

The scoring engine will import a class, with the same name as the plugin, that extends the Plugin class. For instance, a scoring module with the filename foo.py should have a class foo extending Plugin. In this case, capitalization matters, so FOO.py must have the class FOO.

    $ cat cssefwebfront/plugins/foo.py
    import os
    os.environ['DJANGO_SETTINGS_MODULE'] = 'cssefwebfront.settings'
    from django.conf import settings
    from cssefwebfront.models import Score
    from cssefwebfront.ScoringUtils import Plugin
    form cssefwebfront.ScoringUtils import PluginTest
    class foo(Plugin):
        def __init__(self, service_object):
            pass
        deb bar(self):
            pass
        def score(self, team_obj):
            
    $ python
    Python 2.7.9 (default, Jan  7 2015, 11:50:42) 
    [GCC 4.2.1 Compatible Apple LLVM 6.0 (clang-600.0.56)] on darwin
    Type "help", "copyright", "credits" or "license" for more information.
    >>> from cssefwebfront.plugins.foo import foo
    >>>

The one method required to be in foo is a score method, taking a Team object as the first argument, and returning a Score object. The score method in each service module will be called during each scoring interval to score each service. Typically, a service will award 0 points for a service that is scored as down, and will award full points for a service that is scored up. Determining how many points to award is dependent upon the service your plugin is being written for.

To start our foo example, the service module will simply return full points.

    def score(self, team_object):
        new_score = Score()
        new_score.value = self.points
        new_score.message = "service scored as up"

When foo.score is called, a team object is provided as an argument. This becomes necessary when blue teams are given separate subnets, or change usernames and passwords for accounts used to test the service.