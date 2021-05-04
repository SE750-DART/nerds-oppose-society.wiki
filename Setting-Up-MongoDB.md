# Docker Mongo method (platform agnostic)

1. Install Docker For Desktop ([here](https://docs.docker.com/desktop/))
2. Type `docker pull mongo` in your command line
3. Go to the images section of the Docker for Desktop and click "run" on the `mongo:latest` image
   1. Give it the name `nos-db`
   2. Give it the port 27017 (important, don't give it the 27017/tcp)
4. Profit