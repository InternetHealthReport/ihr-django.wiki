This wiki is mainly a set of notes for the operation of IHR website/cluster.

## Local testing/development
* [Setting up the VM for development](https://github.com/InternetHealthReport/django-ihr/wiki/Setting-up-the-VM-for-development)

## Process for adding new datasets:
* [Create new psql table with django and convert it to timescaledb](https://github.com/InternetHealthReport/django-ihr/wiki/Timescaledb)
* Push data to Kafka, [see anomaly detector for an example](https://github.com/InternetHealthReport/kafka-toolbox/blob/master/generic/detector/anomalydetector.py)
* Dump data to psql, [see anomaly detector example](https://github.com/InternetHealthReport/kafka-toolbox/blob/master/psql/consumers/anomalyDetector.py)
* [Add the new dataset to the API](https://github.com/InternetHealthReport/django-ihr/wiki/New-API-endpoint)

