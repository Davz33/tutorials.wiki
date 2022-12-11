# Volumes
<img alt="Docker Logo. This logo belongs to Docker Inc., which own all attached legal rights." src="https://www.svgrepo.com/show/331370/docker.svg" width="200" height="200" /><br/>
<sub><sup>This logo belongs to Docker Inc., which own all attached legal rights.</sub></sup>. 
## List docker containers
`docker ps`
## List docker images
`docker image ls`
## List volume in Docker containers
* List containers first  
`docker ps`  
* Take note of the container id , then :  
`docker inspect -f '{{ .Mounts }}' containerid`


