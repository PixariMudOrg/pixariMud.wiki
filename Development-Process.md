### Introduction

We require everyone who works on the MUD to use our standardized docker environment.

This environment will include the same software and setup used on our Live server. This allows new developers to get up and running quickly and be able to develop against a common environment that everyone uses. It also allows us to reproduce issues without worrying about the differences on each person's computer.

### Cloning the Repository

1. Install a [Git](https://git-scm.com/downloads) client on your computer
2. Navigate to a project directory (e.g. `cd c:\Users\Name\Projects`)
3. Run `git clone https://github.com/PixariMudOrg/pixariMud.git`

### Installing Docker

1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop/) for your computer
2. Install the software and reboot to complete the installation
3. Open **Docker Desktop** and search for `snocrash/pixarimud`
4. Pull the **latest** tag to your local computer

### Running the MUD in Docker

1. Go to **Images** and click the **Run** button (i.e. It looks like a play icon)
2. Expand the **Optional Settings** and make some updates ...
    - Enter a name for the container
        - e.g. PixariMUD
    - Under **Ports**
        - Enter 4000 in the **Host Port** for :4000/tcp
        - Do the same for the 4001 and 4002 ports
    - Under **Volumes**
        - Enter the path to your cloned repository for **Host Path**
            - e.g. `C:\Users\Name\Projects\pixariMud`
        - Enter `/usr/src/game` for **Container Path**
3. Click **Run** again to create a new container for the image
4. This should automatically start the Evennia server
5. It will display the server output in **Containers > Random Name > Logs**
6. You can get a command line and interact with the server in the **Exec** tab
7. Open a MUD client to localhost:4000 or your browser to http://localhost:4001

### Making Updates to the MUD

The MUD runs on a custom [Evennia](https://www.evennia.com) server, which is built on the following philosophy ...

> You create code and then you tell Evennia where that code is and when it should be used.

This means most [modifications](https://www.evennia.com/docs/latest/Howtos/Beginner-Tutorial/Part1/Beginner-Tutorial-Part1-Overview.html) are done through code and added to the [evennia](https://github.com/PixariMudOrg/pixariMud/tree/main/evennia) sub-directory.

**TODO:** Add a short example for creating a [custom command](https://www.evennia.com/docs/latest/Howtos/Beginner-Tutorial/Part1/Beginner-Tutorial-Adding-Commands.html#creating-a-custom-command)

Please make sure to test the new addition, and if everything works as expected, then it can be committed using Git and pushed to the main [branch](https://github.com/PixariMudOrg/pixariMud/tree/main) in our repository.

**TODO:** Explain the local branch / PR process for new features and bug fixes and update the instructions above ^

### Deploying Updates to Test

TODO

### Deploying Updates to Live

TODO