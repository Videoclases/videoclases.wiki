This guide is a how-to install the development environment in Ubuntu 15.04.

# 1. Setting the Virtual environment
First of all, you need to install [virtualenv](https://virtualenv.pypa.io/en/latest/installation.html) and [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/install.html).

Then, you need to create the virtual environment:

`mkvirtualenv vclases`

# 2. Downloading the code
Clone the repository:

`git clone git@github.com:Videoclases/videoclases.git`

# 3. Installing the requirements

`cd videoclases`

`pip install -r requirements.txt`

# 4. Configuring Fabric for remote server deployment

One of the requirements is [Fabric](http://www.fabfile.org/). This app allows to easily execute scripts in the local environment and in servers.

To configure the remote server variables, you need to configure the Fabric secret variables file. First, you need to copy the template file:

`cp project/fabric_secret.py.template project/fabric_secret.py`

After this, replace the variables with your remote server configuration.

# 5. Configuring the application

There is a Fabric script located in the file **fabfile.py** that will change the necessary settings to run the application. The script does the following:

1. It copies the "project/settings_secret.py.template" to "project/settings_secret.py". This file is ignored in the .gitignore file, and its purpose is to keep sensitive information invisible to the repository.
2. It creates the database , originally set as SQLite.
3. It runs the tests.
4. It runs the server.

There are two different ways to run the script:

## 5.1. Creating the database with no data at the beginning

By running this command, the database will be created and no fixtures will be loaded:

`fab install`

## 5.2. Creating the database with some fixtures loaded

By running this command, the database will be created with some of the fixtures in the **fixtures** folder added:

`fab install_with_data`