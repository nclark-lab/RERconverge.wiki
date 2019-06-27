`wem26/rerconverge` is based on `rocker/tidyverse`. Here we list steps to use this Docker image from scratch.

## 1. Install [Docker](https://docs.docker.com/install/)

## 2. Install [Virtualbox](https://www.virtualbox.org/wiki/Downloads) and [Docker Machine](https://docs.docker.com/machine/install-machine/)

## 3. Initialize the [Docker Machine](https://docs.docker.com/machine/get-started/)

## 4. Pull the image and start the container
```
sudo docker run -d -p 8787:8787 -e PASSWORD=<PASSWORD you like> --name <name you prefer> wem26/rerconverge 
```

## 5. Experience RERconverge
Start your web browser with `localhost:8787` or `<Your Docker machine ip address>:8787`.