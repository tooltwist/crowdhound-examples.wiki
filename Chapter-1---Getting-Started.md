1. Check Docker is running on your machine.

        $ docker ps
        CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                                    NAMES
        ...

  If you get a message `Cannot connect to the Docker daemon. Is the docker daemon running on this host?` you might need to start _KiteMatic_, and start a Terminal using _Docker Quickstart Terminal_. If you don't have Kitematic installed, you can get it in Docker Toolbox from [here](https://www.docker.com/products/docker-toolbox).


1. Check you have the standard directories
You will need to have these directories: `~/Configs`, `~/Configs-special` and `/Development`. If required, you can create these directories with these commands:

        $ mkdir -p ~/Configs; mkdir -p ~/Configs-special
        $ sudo mkdir -p /Development; sudo chown `whoami` /Development

1. Check ttutil is installed
  Run the command `ttutil-hello`. If it does not exist, you will need to install the ToolTwist utilities.

        $ cd /Development
        $ git clone http://public@configs.tooltwist.com/r/ttutil.git
        [password is 'public']

  Then add this to ~/.bash_profile:

        export PATH=$PATH:/Development/ttutil

  Open a new tab in Terminal and try `ttutil-hello` again.

1. Check node and npm are installed

  If the command `npm` cannot be found, install Node from https://nodejs.org/en/download.

  You will also need the `supervisor` command installed.

        $ sudo npm install -g supervisor

1. Download crowdhound-examples configuration.

        $ cd ~/Configs
        $ git clone http://public@configs.tooltwist.com/r/crowdhound-examples.git
        [password is 'public']
        $ cd ~/Configs-special
        $ git clone http://public@configs.tooltwist.com/r/special/crowdhound-examples.git
        [password is 'public']
        $ cd crowdhound-examples/dev-all

  Note: for the clone to work, you will need access to the ToolTwist configuration server. Currently that is only available in the office. You can check you have access to this site by visiting http://configs.tooltwist.com.

1. Download the tutorial examples and source code from Github.

        $ ./CHECKOUT-PROJECTS

1. Run CrowdHound on your machine.

        $ ./0.purge
        ...
        $ ./1.prepare
        ...
        $ ./2.up
        ...
        $ ./4.run-curia
        (start a new terminal)
        $ ./6.load-data

1. Fire up the examples server.

  At this time it is best to fire up a separate Terminal, preferably with a different color.

  You should now have a directory /Development/projects/crowdhound-examples




