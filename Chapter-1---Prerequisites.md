### Check **Docker** is running on your machine.

        $ docker ps
        CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                                    NAMES
        ...

  If you get a message `Cannot connect to the Docker daemon. Is the docker daemon running on this host?` you might need to start _KiteMatic_, and start a Terminal using _Docker Quickstart Terminal_. If you don't have Kitematic installed, you can get it in Docker Toolbox from [here](https://www.docker.com/products/docker-toolbox).


### Check you have the **standard directories**
You will need to have these directories: `~/Configs`, `~/Configs-special` and `/Development`. If required, you can create these directories with these commands:

        $ mkdir -p ~/Configs; mkdir -p ~/Configs-special
        $ sudo mkdir -p /Development; sudo chown `whoami` /Development

### Check the **ttutil** commands are installed
  Run the command `ttutil-hello`. If it does not exist, you will need to install the ToolTwist utilities.

        $ cd /Development
        $ git clone http://public@configs.tooltwist.com/r/ttutil.git
        [password is 'public']

  Then add this to ~/.bash_profile:

        export PATH=$PATH:/Development/ttutil

  Open a new tab in Terminal and try `ttutil-hello` again.

### Check **node** and **npm** are installed

  If the command `npm` cannot be found, install Node from https://nodejs.org/en/download.

  You will also need the `supervisor` command installed. If it is not, install it using:

        $ sudo npm install -g supervisor


***Next: [[Chapter 2 - Getting-Started]]***
  