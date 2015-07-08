# Installation via SSH
Is very simple the installation of TrackYourPenguin on a server via SSH, just follow this guide.
## Requirements
To install easily TrackYourPenguin on a server, using SSH conection you have to follow this steps:
* A server which provides you SSH access(Any server, Cloud server recommended).
* A UNIX Operative System installed on the server(Ubuntu is recommended).

## Installation
### Access the server via SSH:
Open your terminal and write

    ssh User@127.0.0.1 -p 22

Where:

`User`: The user of your server.

`127.0.0.1`: The IP of your server.

`22`: The SSH port.

### Make a directory where TrackYourPenguin is going to go(UNIX)

    sudo mkdir /var/www/TrackYourPenguin

### Access the folder

    cd /var/www/TrackYourPenguin

### Download the latest version of TrackYourPenguin on your folder

    curl https://github.com/Zerquix18/TrackYourPenguin/archive/1.1.zip .

### Configure TrackYourPenguin

Use this guide to configurate it https://github.com/Zerquix18/TrackYourPenguin/wiki/Installation