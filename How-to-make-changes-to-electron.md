# Connecting and making changes to electron

Before being able to make changes to electron on the raspberry pi you'll have to download filezilla from here:

[https://filezilla-project.org/](https://filezilla-project.org/) 

Open up Filezilla and fill in the necessary login information:



*   Host: ip of the raspberry pi, can be found using ifconfig
*   Username: pi
*   Password: raspberry
*   Port: 22

After connecting you should see a screen similar to this:
![](https://i.imgur.com/hdS8GZC.png)


In this menu there is one folder named smartmirror. Here you can drop your new files or upload your edited files.
After uploading the files you can reboot the pi to check if everything works correct. 

If the smartmirror folder is not yet made download the source from gitlab, download all the node packages and copy everything to the new made folder.

### Navigtaion changes
For more information about making changes in the navigation, check the [Navigation documentation](Navigation in electron)