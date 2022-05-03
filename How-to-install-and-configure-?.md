# Pre-requis

To install Positivity, there is some pre-requis:
- Website server (apache/nginx/...)
- PhP
- PDO extension enabled in PhP config

# Installation

1) Get the Positivity's content by one of those way:
- Download latest release [here](https://github.com/Elikill58/Positivity/releases)
- Clone the git with `git clone https://github.com/Elikill58/Positivity`
- Download the data [here](https://github.com/Elikill58/Positivity/archive/refs/heads/master.zip)

2) Put all content in your website folder (in `/var/www/html` by default, on linux).

# Configuration

Now, go at http://your-website.com/config and config your server on a page like that:

![image](https://user-images.githubusercontent.com/17381066/166063145-f49d7159-e1cf-49f0-bad6-5083e5202b07.png)

The left column is for the database informations that should contains data.

The right column contains the web admin user, which will be able to manage the website, users etc.

About "on header" config (link/server name) are for this (on top left) :

![image](https://user-images.githubusercontent.com/17381066/166063863-4073a523-a81f-471f-8b6b-0474a9cf32ce.png)

In the screen, the example of "server name" is "Local". The objective is to set your server name instead of "Negativity" or something.

### Everything done !

# Re-installation

To re-install Positivity, you just have to remove the file `include/settings.txt`. You can also directly change it.

_**Warn:**_ If you change the selected database to another one which didn't have a Positivty installation, you will have issues because users will not be added. 