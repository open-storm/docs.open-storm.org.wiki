Jenkins will not have access to the systemd journal by default. To give jenkins permission to access the systemd journal, use the following command:

`sudo usermod -a -G systemd-journal jenkins`