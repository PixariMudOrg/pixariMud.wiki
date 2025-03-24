### Introduction

We require everyone who works on the MUD to use our standardized development environment.

This environment will include the same software and setup used on our Live server. This allows new developers to get up and running quickly and to be able to develop against a common environment that everyone uses. It also allows us to reproduce issues without worrying about the differences on each person's computer.

### Cloning the Repository

1. Install a [Git](https://git-scm.com/downloads) client on your computer
2. Navigate to a project directory (e.g. cd c:\User\<Username>\Projects)
3. Run `git clone https://github.com/PixariMudOrg/pixariMud.git`

### Installing Docker

1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop/) for your computer
2. Install the software and reboot to complete the installation
3. Open **Docker Desktop** and search for `snocrash/pixarimud`
4. Pull the **latest** tag to your local computer

### Running the MUD in Docker

1. Go to **Images** and click the **Run** button (i.e. It looks like a play icon)
2. Click **Run** again to create a new container for the image
3. This should automatically start the Evennia server
4. It will display the server output in **Containers > Random Name > Logs**
5. You can get a command line and interact with the server in the **Exec** tab
6. Open a MUD client to localhost:4000 or your browser to http://localhost:4001

### Making Updates to the MUD

TODO

### Deploying Updates to Test

TODO

### Deploying Updates to Live

TODO