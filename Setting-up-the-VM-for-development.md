
    Log to the VM (ssh localhost -p 22222, romain:romain)
    Copy your ssh private key to access the host with the postgresql db
    Setup your psql login name in ~/iwr/internetHealthReport/internetHealthReport/settings.py
    Stop the local postgres server and ssh-forward to the remote db with this command: cd ~; sh runWebsite.sh
    Restart the webserver: sudo service apache2 restart
    See the website at: http://localhost:12345
