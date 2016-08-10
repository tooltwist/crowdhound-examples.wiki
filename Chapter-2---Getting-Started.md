### Download crowdhound-examples configuration.
(Password for the clone commands is 'public')

        $ cd ~/Configs
        $ git clone http://public@configs.tooltwist.com/r/crowdhound-examples.git
        $ cd ~/Configs-special
        $ git clone http://public@configs.tooltwist.com/r/special/crowdhound-examples.git
        $ cd crowdhound-examples/dev-all

Note: for the clone to work, you will need access to the ToolTwist configuration server. Currently that is only available in the office. You can check you have access to this site by visiting http://configs.tooltwist.com.

### Download the tutorial examples and source code from Github.

        $ ./CHECKOUT-PROJECTS

### Run CrowdHound on your machine.

        $ ./0.purge
        ...
        $ ./1.prepare
        ...
        $ ./2.up
        ...
        $ ./4.run-curia
        (start a new terminal)
        $ ./6.load-data


### Update your hosts file

Run `sudo vi /etc/hosts` (or use your editor of choice) and add the following line to the end of the file:

    127.0.0.1	crowdhound-examples

### Fire up the examples server.

At this time it is best to fire up a separate Terminal, preferably with a different color.

    $ cd /Development/projects/crowdhound-examples/crowdhound-examples
    $ ./example-server

Check the server is running by opening your browser at <http://localhost:8080/tutorials/4.5-mixed-content.html>. You should see a full blog about Jetpacks. If you see any problems, open the Javascript console.

_Next: [[Chapter 3 - Introduction to Crowdhound]]_  

