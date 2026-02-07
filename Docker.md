# Install Docker on Ubuntu 22.04

## Remove old/conflicting packages (optional but safe step)

`sudo apt remove -y docker docker-engine docker.io containerd runc`

## Update system & install prerequisites

`sudo apt update`
`sudo apt install -y ca-certificates curl gnupg lsb-release`

## Add Docker’s official GPG key

`sudo mkdir -p /etc/apt/keyrings`
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg \`
 `| sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`
`sudo chmod a+r /etc/apt/keyrings/docker.gpg`

## Add Docker repository

`echo \`
`"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \`
`https://download.docker.com/linux/ubuntu \`
`$(lsb_release -cs) stable" \`
`| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

## Install Docker Engine

`sudo apt update`
`sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

## Verify installation

`sudo docker run hello-world`

## Run Docker without `sudo `(Optional but recommended)

`sudo usermod -aG docker $USER`
`newgrp docker`

**Test:** `docker ps`

## Enable Docker on boot

`sudo systemctl enable docker`
`sudo systemctl start docker`

## Check versions

`docker --version`
`docker compose version`

## Notes for production

* Use rootless Docker if required
* Configure /etc/docker/daemon.json for:
* log rotation
* registry mirrors
* cgroup driver
* On Ubuntu 22.04, Docker uses cgroup v2 by default (works fine)
