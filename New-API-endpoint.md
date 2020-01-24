### These are the steps to add a new API endpoint to the IHR website:
* Add a new serializer in [serializers.py](https://github.com/InternetHealthReport/django-ihr/blob/master/serializers.py). Don't forget to import the new model!
* Add a new class filter, class view and entry in restful_API (see [views.py](https://github.com/InternetHealthReport/django-ihr/blob/master/views.py)). Don't forget to import the new model and serializer!
* Add a new entry in [urls.py](https://github.com/InternetHealthReport/django-ihr/blob/master/urls.py)
* restart apache: sudo service apache2 restart

### In case of problems
Look at apache logs (/var/log/apache2/error.log) or django logs (/var/log/django-ihr/django-info.log)