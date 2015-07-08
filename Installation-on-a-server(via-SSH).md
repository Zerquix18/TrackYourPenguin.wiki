# Installation via SSH
It's very simple to installTrackYourPenguin on a server via SSH, just follow this guide.
## Requirements
To install easily TrackYourPenguin on a server, using SSH conection you have to follow this steps:
* A server which provides you SSH access(Any server, Cloud server recommended).
* A UNIX Operative System installed on the server(Ubuntu is recommended).

## Installation
### Access the server via SSH:
Open your terminal and write

    ssh User@127.0.0.1 -p 22

Where:

`User`: The user of your server (or your PC user).

`127.0.0.1`: The IP of your server.

`22`: The SSH port.

### Make a directory where TrackYourPenguin is going to go(UNIX)

    sudo mkdir /var/www/

Where:
`/var/www/` is the root directory of your server.

### Access to the folder

    cd /var/www/

### Download the latest version of TrackYourPenguin on your folder and unzip it

    wget https://github.com/Zerquix18/TrackYourPenguin/archive/1.1.zip

    unzip 1.1.zip

Where:
`1.1` is the version of TrackYourPenguin that you want.

### Rename the folder

You can also rename the folder to access easier to it.

    mv TrackYourPenguin* typ/

### Configure TrackYourPenguin

Use this guide to configurate it https://github.com/Zerquix18/TrackYourPenguin/wiki/Installation