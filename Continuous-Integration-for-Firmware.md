### Spinning up the CI Server

- Create a new EC2 instance running the latest version of ubuntu with greater than 10 GB allocated to the root directory (I will use 20 GB).
- Open inbound ports 8080 and 50000

### Installing Jenkins on the Master instance
- Log in to the server via ssh
- Install docker: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04
- Follow the instructions for installing jenkins using docker: https://jenkins.io/doc/book/installing/
- These instructions are reproduced here:

#### Installing docker

```
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce
```

#### Installing jenkins via docker

```
sudo docker run \
  -u root \
  --rm \
  -d \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkinsci/blueocean
```

### Miscellaneous

Jenkins will not have access to the systemd journal by default. To give jenkins permission to access the systemd journal, use the following command:

`sudo usermod -a -G systemd-journal jenkins`