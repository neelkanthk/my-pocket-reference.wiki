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

## Reclaiming Disk Space

**Step 1: Check disk usage**
`df -h /var/lib/jenkins`
`df -h /`

**Step 2: Clean Docker safely (MOST IMPACT)**

`docker system prune -af`

This removes:

* Stopped containers
* Unused images
* Build cache
* Dangling networks


**Step 3: Remove unused volumes (optional but powerful) ⚠️ Only if you’re OK deleting unused volumes**

`docker volume prune -f`

_If your DB data is in active volumes, they will NOT be removed._

**Step 4: Clean Jenkins workspaces**

`rm -rf /var/lib/jenkins/workspace/*`

_Safe because:_

Jenkins will recreate workspaces automatically

**Step 5: Restart Jenkins**

`sudo systemctl restart jenkins`

This forces Jenkins to:

* Recheck disk space
* Re-enable executors

**Step 6: Verify recovery**
`df -h /var/lib/jenkins`

Then check Jenkins UI:

* Build queue clears
* Executors become available
* Pipeline starts immediately

## Prevent this from happening again (IMPORTANT)

**1. Add automatic Docker cleanup (cron)**

0 3 * * * docker system prune -af

**2. Limit Jenkins build retention**

In Jenkins UI:

`Job → Configure → Discard Old Builds`

`Set:`

`Keep last 10–20 builds`

`Or last 7 days`

**3. Reduce Docker build cache growth**

In your Jenkinsfile (optional):

`post {`
    `always {`
        `sh 'docker system prune -af || true'`
    `}`
`}`

## COMPLETE DOCKER RESET (from scratch)

1. Stop ALL running containers
`docker stop $(docker ps -aq) 2>/dev/null || true`

2. Remove ALL containers
`docker rm $(docker ps -aq) 2>/dev/null || true`

3. Remove ALL volumes (THIS DELETES DATABASE DATA)
`docker volume rm $(docker volume ls -q) 2>/dev/null || true`

4. Verify: `docker volume ls` # should be empty

5. Remove ALL custom networks
`docker network rm $(docker network ls -q) 2>/dev/null || true`

6. Remove ALL images
`docker rmi $(docker images -aq) 2>/dev/null || true`

7. Prune EVERYTHING (final cleanup)
`docker system prune -a --volumes -f`

8. Restart Docker daemon
`sudo systemctl restart docker`

9. Sanity Check (Must be empty)
`docker ps -a        # no containers`
`docker images       # no images`
`docker volume ls    # no volumes`
`docker network ls   # only default networks`

10. Start Everything Fresh
`docker compose up -d --build`