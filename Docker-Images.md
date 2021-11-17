# Zeek Docker image repositories

We use two repositories on the Docker Hub to publish images:

- https://hub.docker.com/r/zeekurity/zeek contains images for our releases. The latest feature release is tagged `latest`, and our latest LTS release is tagged `lts`. To run these, use the following:

  ```
  $ docker run -it zeekurity/zeek
  root@f1f6c4687063:/# zeek --version
  zeek version 4.1.1
  ```

  ```
  $ docker run -it zeekurity/zeek:lts
  root@736799d46016:/# zeek --version
  zeek version 4.0.4
  ```

  You can also run specific versions:

  ```
  $ docker run -it zeekurity/zeek:4.1.1
  root@f5d11e37055d:/# zeek --version
  zeek version 4.1.1
  ```

- https://hub.docker.com/r/zeekurity/zeek-dev contains an image for our master branch. It updates every time we merge into master.

  ```
  $ docker run -it zeekurity/zeek-dev
  root@840742a29e59:/# zeek --version
  zeek version 4.2.0-dev.333
  ```

# Image content

Our Docker images run a recent Debian distro and provide a default installation of the Zeek distribution into `/usr/local/zeek`, including `zkg` and the remaining Zeek toolchain. The `/usr/local/zeek/bin` folder is in `PATH`. The image has no custom entrypoint and doesn't automatically run Zeek. To keep the image sizes relatively small, our images also do not ship with a development environment by default. 

For more specific Zeek applications, please derive from our images and customize as needed.

# Pointers

- Our [Dockerfile](https://github.com/zeek/zeek/blob/master/docker/Dockerfile)
- Our image-building [Github workflow](https://github.com/zeek/zeek/blob/master/.github/workflows/docker.yml)