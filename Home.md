Welcome to the docker-training wiki!

### Launching the jenkins as a docker container
**docker run --name jenkins -p 8080:8080 -p 50000:50000 -v ~/var/jenkins_home:/var/jenkins_home jenkins**

### ## Launching the git lab as a docker container
docker pull gitlab/gitlab-ce

http://docs.gitlab.com/omnibus/docker/README.html