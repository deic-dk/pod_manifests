MongoDB database for PerQueue, on Ubuntu 24.04. Use it together with "PerQueue with browser terminal (DTU Energy SDL Scatterlab)".

The address and password for PerQueue are saved in `sdl/perqueue.env` in the local ScienceData files. To keep the password off your synced computers, set "Hide from sync clients" for the folder `sdl` in your ScienceData settings, under "Folder visibility rules".

Choose the instance type **disk2tb** or **disk4tb** to keep the data when the container is deleted. A new container with the same name will use it again.

To see the MongoDB admin password, log in with SSH as `sciencedata` and run:

```
sudo cat /mnt/sdl/admin-password
```

The setup log is `/tmp/mongodb-setup.log`.
