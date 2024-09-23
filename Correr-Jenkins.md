`docker network create jenkins`


`docker run \`
  `--name jenkins-blueocean \`
  `--restart=on-failure \`
  `--detach \`
  `--network jenkins \`
  `--env DOCKER_HOST=tcp://docker:2376 \`
  `--env DOCKER_CERT_PATH=/certs/client \`
  `--env DOCKER_TLS_VERIFY=1 \`
  `--publish 8080:8080 \`
  `--publish 50000:50000 \`
  `--volume jenkins-data:/var/jenkins_home \`
  `--volume jenkins-docker-certs:/certs/client:ro \`
  `myjenkins-blueocean:2.462.2-1`

`FROM jenkins/jenkins:2.361.1-jdk11`
`USER root`
`RUN apt-get update && apt-get install -y lsb-release`
`RUN curl -fsSLo /usr/share/keyrings/docker-archive-keyring.asc \`
  `https://download.docker.com/linux/debian/gpg`
`RUN echo "deb [arch=$(dpkg --print-architecture) \`
  `signed-by=/usr/share/keyrings/docker-archive-keyring.asc] \`
  `https://download.docker.com/linux/debian \`
  `$(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list`
`RUN apt-get update && apt-get install -y docker-ce-cli`
`USER jenkins`
`ENV JAVA_OPTS "-Dhttps.proxyHost=172.19.78.167 -Dhttps.proxyPort=3128"`
`RUN echo $JAVA_OPTS`
`RUN jenkins-plugin-cli --verbose --plugins "blueocean:1.25.6 docker-workflow:1.29"`