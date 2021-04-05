## Container environment using Docker for learning and developing AI on the Internet of Things

* [Setup  Github](https://docs.google.com/presentation/d/e/2PACX-1vSfG5_gSPz_MZYnT33gz19jcuDpkCcWc68RVRWdUpjq1kW6b0JQMCpwAJeC7c3sYnmBQXozslfjNC3H/pub?start=false&loop=false&delayms=3000&slide=id.p)

* Build

 1. `iotai_container_env/infer $`

```
docker-compose build
```

 2. `iotai_container_env/train $`
Training docker image adds training and development tools to inference container. 

```
docker-compose build
```


* Run
~/.bashrc or ~/.alias

```
alias iotai_train='docker run --rm -u $(id -u):$(id -g) --name iotai_train --runtime=nvidia -it -v  "/etc/passwd:/etc/passwd:ro" -v  "/etc/group:/etc/group:ro" -v "/home:/home" --memory=16g  --shm-size=16g -p "780:80" -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=$DISPLAY iotai_train_gpu:latest bash'
```

```
alias iotai_infer='docker run --rm -u $(id -u):$(id -g) --name iotai_infer --runtime=nvidia -it -v  "/etc/passwd:/etc/passwd:ro" -v  "/etc/group:/etc/group:ro" -v "/home:/home" --memory=16g  --shm-size=16g -p "780:80" -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=$DISPLAY iotai_infer_gpu:latest bash'
```

