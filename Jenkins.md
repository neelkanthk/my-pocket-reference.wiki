# Install Jenkins on Ubuntu 22.04

## Installation of Java

Update the Debian apt repositories, install OpenJDK 21, and check the installation using the following commands:

`sudo apt update`
`sudo apt install fontconfig openjdk-21-jre`
`java -version`

If the installation was successful, you should see an output similar to the following:

`openjdk 21.0.8 2025-07-15`
`OpenJDK Runtime Environment (build 21.0.8+9-Debian-1)`
`OpenJDK 64-Bit Server VM (build 21.0.8+9-Debian-1, mixed mode, sharing)`

## Install Jenkins LTS release

`sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \`
  `https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key`
`echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \`
  `https://pkg.jenkins.io/debian-stable binary/ | sudo tee \`
  `/etc/apt/sources.list.d/jenkins.list > /dev/null`
`sudo apt update`
`sudo apt install jenkins`

## Test Jenkins version

`jenkins --version`

## Start Jenkins

1. Enable the Jenkins service to start at boot: `sudo systemctl enable jenkins`

2. Start the Jenkins service: `sudo systemctl start jenkins`

3. Check the status of the Jenkins service: `sudo systemctl status jenkins`

# Uninstall Jenkins

1. `sudo systemctl stop jenkins`
2. `sudo apt-get remove --purge jenkins`
3. `sudo rm -rf /var/lib/jenkins`
4. `sudo userdel jenkins`
5. `sudo groupdel jenkins` # (if groupdel command exists)
6. `sudo rm /etc/apt/sources.list.d/jenkins.list`