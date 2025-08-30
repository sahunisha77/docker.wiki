step by step process to install docker

https://www.youtube.com/watch?v=bw-bMhlhcpg


install docker
https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-win-amd64&_gl=1*p1s0km*_gcl_au*OTIwNDMyNzA0LjE3NTUyNzU2OTg.*_ga*NzYyNjUyMDEuMTc1NTI3NTY5OA..*_ga_XJWPQMJYHQ*czE3NTU2MTU3MTgkbzIkZzEkdDE3NTU2MTc3MTckajU2JGwwJGgw

insrall wsl

check commands 
 wsl
Enter new UNIX username: nisha sahu
New password:6781
Retype new password:6781
start uuntu from window start menu
lsb_release -a
 sudo apt-get update
 sudo apt install docker.io 
sudo systemctl enable docker
sudo systemctl status docker 
sudo systemctl start docker
 sudo docker run hello-world

Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
17eec7bbc9d7: Pull complete
Digest: sha256:a0dfb02aac212703bfcb339d77d47ec32c8706ff250850ecc0e19c8737b18567
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:


https://www.youtube.com/watch?v=exmSJpJvIPs

https://www.youtube.com/watch?v=0GgBi8yNQT4&t=402s






