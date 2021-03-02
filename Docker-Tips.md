## docker image の 作成
```
$ docker build -t [docker_image_name] -f ./Dockerfile .
```

## docker コンテナ実行
```
$ docker run -it --rm [docker_image_name] [command]
```

## dockerfile
- dockerfileを作成するときは、よりサイズが小さくなるように設計する。(alpine linux環境を使うのがおすすめ)
## 参考
- https://docs.docker.jp/engine/reference/commandline/run.html

 
 