Please refer Docker Compose page for starting the docker registry and docker registry UI in docker

Since you have already provisioned in docker registry and docker registry ui container, you can find 2 images when you execute the **docker images** command
* docker images
  registry                         2                      c2a449c9f834        6 days ago          33.2 MB
  hyper/docker-registry-web        latest                 0db5683824d8        9 months ago        599 MB

how to push the local image to docker registry ?
***
* docker tag registry 192.168.99.100:5000/registry
*  docker tag hyper/docker-registry-web 192.168.99.100:5000/docker-registry-web

Now run    

* docker images 
   registry                         2                      c2a449c9f834        6 days ago          33.2 MB
   hyper/docker-registry-web        latest                 0db5683824d8        9 months ago        599 MB
   192.168.99.100:5000/registry     latest                 c2a449c9f834        6 days ago          33.2 MB 
   192.168.99.100:5000/registry-web   latest                 0db5683824d8        9 months ago      599 MB

* docker push 192.168.99.100:5000/reigstry-web
* docker push 192.168.99.100:5000/registry