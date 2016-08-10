1. Check Docker is running on your machine.

      $ docker ps
      CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                                    NAMES
    ...

  If not, Docker Toolbox can be installed from https://www.docker.com/products/docker-toolbox.

 
2. Download and run CrowdHound on your machine.

      $ mkdir -p ~/Configs
      $ cd ~/Configs
      $ git clone http://admin@configs.tooltwist.com/r/special/crowdhound-examples.git
      $ cd crowdhound-examples/dev-all
      $ ./0.purge
      ...
      $ ./1.prepare
      ...
      $ ./2.up
      ...
      $ ./4.run-curia
      (start a new terminal)
      $ ./6.load-data
      
CrowdHound should now be running. Next you download the tutorial examples.

      $ ./CHECKOUT-PROJECTS






