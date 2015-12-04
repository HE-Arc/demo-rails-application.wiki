# Installation on Windows.

1. Download this repo as a ZIP
2. Extract it as `ror` somewhere
3. (Install and/or) Open [Kitematic](https://kitematic.com/)
4. Open Docker CLI (from the bottom left-hand corner)
5. go into the ror folder
6. `docker-compose.exe build`
7. `docker-compose.exe up` or `docker-compose.exe up -d` to run it in the background.
8. Open another container
9. `docker.exe exec -it ror_web_1 /bin/bash`
10. get the IP `docker-machine.exe ip default`
11. open a browser and visit this ip address on port 3000

Et voilà!
