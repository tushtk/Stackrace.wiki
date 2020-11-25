# Docker commands

docker create <image_name>

docker start -a <cont_id>

docker system prune - Remove all exited containers 

docker logs <cont_id>

docker stop -> sends a SIGTERM (terminate signal) -> asks the container to terminate.. which gives time to start shutdown procedure (10 sec)

docker kill -> doesnt get time to cleanup
 
1. Cli into the container
2. prepare a Dockerfile 

FROM alpine
Run apk -add --update redis
CMD ["redis-server"]


docker build . 