Welcome to the docker-training wiki!

### Launching the jenkins as a docker container
**docker run --name jenkins -p 8080:8080 -p 50000:50000 -v ~/var/jenkins_home:/var/jenkins_home jenkins**

### ## Launching the git lab as a docker container
docker pull gitlab/gitlab-ce

http://docs.gitlab.com/omnibus/docker/README.html
~~~json
web:
  image: 'gitlab/gitlab-ce:latest'
  restart: always
  hostname: 'gitlab.example.com'
  environment:
    GITLAB_OMNIBUS_CONFIG: |
      external_url 'http://gitlab.example.com:9090'
      gitlab_rails['gitlab_shell_ssh_port'] = 2224
  ports:
    - '9090:9090'
    - '2224:22'
  volumes:
    - '/srv/gitlab/config:/etc/gitlab'
    - '/srv/gitlab/logs:/var/log/gitlab'
    - '/srv/gitlab/data:/var/opt/gitlab'
~~~
copy the contents to file called docker-compose.yml
docker-compose up

run local registry 
docker run -d -p 5000:5000 --restart always --name registry registry:2
https://hub.docker.com/r/hyper/docker-registry-web/
https://www.dontpanicblog.co.uk/2016/07/08/building-tagging-and-pushing-docker-images-with-maven/
http://container-solutions.com/running-docker-in-jenkins-in-docker/ 

### How to push images to private registry 
in case you were using boot2docker image, edit the /var/lib/boot2docker/profile
add --insecure-registry 192.168.99.100:5000 to EXTRA_ARGS
`
   EXTRA_ARGS='--label provider=virtualbox
               --insecure-registry 192.168.99.100:5000'
   CACERT=/var/lib/boot2docker/ca.pem
   DOCKER_HOST='-H tcp://0.0.0.0:2376'
   DOCKER_STORAGE=aufs
   DOCKER_TLS=auto
   SERVERKEY=/var/lib/boot2docker/server-key.pem
   SERVERCERT=/var/lib/boot2docker/server.pem

for other falvours of operating system add a file called daemon.json in /etc/docker/daemon.json

```json
{
    "insecure-registries": ["192.168.99.100:5000"]
}

