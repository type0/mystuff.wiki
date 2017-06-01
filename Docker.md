[docker on windows](https://docs.docker.com/docker-for-windows/)

# list containers
`docker ps -a`
`docker ps -l`

# attach to bash on container and get a bash shell
`docker exec -it <container_id> bash`

reference:
[stack overflow](https://stackoverflow.com/questions/30172605/how-to-get-into-a-docker-container)

# get a container's info
`docker inspect <container_id>`


# get the ip of a container
`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_id or container_name>`

reference:
[stack overflow](https://stackoverflow.com/questions/17157721/how-to-get-a-docker-containers-ip-address-from-the-host)


# posh-docker (powershell addon for auto-complete)
http://ricostacruz.com/cheatsheets/docker.html

# Download a Docker Container
`docker pull fedora`

# Run a Docker Container
Setting up a basic Fedora container with a bash shell requires a single command, “docker”:

`docker run -i -t fedora /bin/bash`

Breaking down that command:

docker run will run a command in a new container
`-i` attaches stdin and stdout
`-t` allocates a tty
fedora indicates that we’ll be using the standard Fedora container
`/bin/bash` provides us with our shell
That’s it! You’re now using a bash shell inside of a Fedora Docker container.

To disconnect, or detach, from the shell without exiting, 
use the escape sequence: Ctrl + p followed by Ctrl + q.

# Search for other community containers
`docker search fedora`