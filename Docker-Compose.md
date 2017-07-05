docker-compose.yml file to start the docker registry and docker registry web
~~~yml
version: '2'
services:
    registry-srv1:
        restart: always
        image: registry:2
        ports:
            - 5000:5000
        volumes:
            - /var/registry:/var/lib/registry
    registry-web1:
        restart: always
        image: hyper/docker-registry-web 
        ports:
            - 8080:8080
        environment:
            - REGISTRY_URL=http://registry-srv1:5000/v2
            - REGISTRY_NAME=localhost:5000
        links:
            - registry-srv1
        volumes:
            - /var/registry-web/data:/data
~~~
* docker-compose up -d      
 Starts 2 containers i.e docker registry and docker registry ui   
* docker-compose stop   
stop 2 containers together  
* docker-compose rm    
remove 2 containers together
* docker-compose rm --volumes
removes 2 containers along with volumes

    
