
# pytorch docker 설치

```
$ docker pull pytorch/pytorch
$ docker run -dit --name pytorch --mount src="d:\gitworkspace",dst=/gitworkspace,type=bind -p 8888:8888 --gpus all --restart=always pytorch/pytorch
```

# docker 안에서 jupyter 설치

```
$ docker exec -it pytorch/pytorch bash
# conda install jupyter
# conda install jupyterlab
```

## jupyterlab 환경설정
```
# jupyter lab --generate-config
Writing default config to: /root/.jupyter/jupyter_notebook_config.py
# vi /root/.jupyter/jupyter_notebook_config.py
```
아래의 내용 수정
`c.NotebookApp.notebook_dir = '/gitworkspace/jupyter/lab/'`

## jupyterlab 실행
```
# jupyter lab --ip=0.0.0.0 --port=8888 --allow-root
```

# Getting started with CUDA on Ubuntu on WSL 2

> https://ubuntu.com/blog/getting-started-with-cuda-on-ubuntu-on-wsl-2

# 참고
- https://89douner.tistory.com/m/96?category=878197
- https://jybaek.tistory.com/791
