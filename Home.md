Welcome to the django-ihr wiki!

* Setting up the VM for development
1. Log to the VM (ssh localhost -p 22222, romain:romain)
2. Copy your ssh private key to access the host with the postgresql db
3. Setup your psql login name in ~/iwr/internetHealthReport/internetHealthReport/settings.py
4. Stop the local postgres server and ssh-forward to the remote db with this command: cd ~; sh runWebsite.sh
5. Restart the webserver: sudo service apache2 restart
6. See the website at: http://localhost:12345

