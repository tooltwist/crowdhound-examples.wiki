1. Check Docker is running on your machine.

        $ docker ps
        CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                                    NAMES
        ...

  If not, Docker Toolbox can be installed from https://www.docker.com/products/docker-toolbox.


1. Download crowdhound-examples configuration.

        $ mkdir -p ~/Configs-special
        $ cd ~/Configs-special
        $ git clone http://admin@configs.tooltwist.com/r/special/crowdhound-examples.git
        $ cd crowdhound-examples/dev-all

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




