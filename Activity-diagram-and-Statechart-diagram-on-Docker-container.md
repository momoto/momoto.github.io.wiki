docker images
docker rmi

docker run -d -p 8080:80 -v ~/Workspace:/var/shared --privileged --name workspace momoto/workspace:latest /sbin/init
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

docker ps -a
docker stop  -- Stop one or more running containers
docker kill  -- Kill one or more running containers
docker rm

docker commit c16378f943fe rhel-httpd
docker push [OPTIONS] NAME[:TAG]
docker pull