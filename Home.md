# Installation on Windows.

1. Create a `ror` folder somewhere.
2. Put this `docker-compose.yml` in it: https://gist.github.com/greut/8268bee00c23908df0db
3. Install and launch [Kitematic](https://kitematic.com/)
4. Open Docker CLI (from the bottom left-hand corner)
5. go into your `ror` folder
6. `docker-compose.exe up -d` (`-d` means `daemon`, the logs are visible in Kitematic)
7. get the IP address of the container: `docker-machine.exe ip default` (because it's running within VirtualBox)
8. Launch a bash shell in the `web` container: `docker.exe exec -it ror_web_1 /bin/bash`

Et voilà!
