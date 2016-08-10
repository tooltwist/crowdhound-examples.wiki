### 1. Download crowdhound-examples configuration.

        $ cd ~/Configs
        $ git clone http://public@configs.tooltwist.com/r/crowdhound-examples.git
        [password is 'public']
        $ cd ~/Configs-special
        $ git clone http://public@configs.tooltwist.com/r/special/crowdhound-examples.git
        [password is 'public']
        $ cd crowdhound-examples/dev-all

  Note: for the clone to work, you will need access to the ToolTwist configuration server. Currently that is only available in the office. You can check you have access to this site by visiting http://configs.tooltwist.com.

### 2. Download the tutorial examples and source code from Github.

        $ ./CHECKOUT-PROJECTS

### 3. Run CrowdHound on your machine.

        $ ./0.purge
        ...
        $ ./1.prepare
        ...
        $ ./2.up
        ...
        $ ./4.run-curia
        (start a new terminal)
        $ ./6.load-data

### 4. Fire up the examples server.

  At this time it is best to fire up a separate Terminal, preferably with a different color.

  You should now have a directory /Development/projects/crowdhound-examples




