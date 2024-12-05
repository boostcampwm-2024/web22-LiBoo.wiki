backend

ㄴ rtmpServer

ㄴ apiServer

ㄴ .env

위와 같이 backend 디렉토리 아래에 rtmpServer, apiServer 디렉토리와 .env 가 같은 레벨에 둔다면 두 서버가 .env 를 공유해서 사용할 수 있을 것이다.

그런데 dockerfile 로 rtmpServer 와 apiServer 를 각각 컨테이너로 띄우게 되면 .env 의 위치가 애매해진다.

## env 직접 복사

```yaml
FROM node:20-alpine

...
WORKDIR /app

# Copying all the files
COPY . ./
COPY ../.env ../
...
```

컨테이너의 워킹 디렉토리를 /app 으로 지정해두고 .env 를 app 과 같은 레벨에 넣어주면 얼추 비슷해지긴 한다.

/root

ㄴ app

ㄴ rtmpServer

ㄴ .env

docker-compose 에서 environment 에 직접 환경변수를 조작하는 방법도 있을 것 같다.

## docker-compose 활용

```yaml

version: "3.9"
services:
  rtmp-server:
    container_name: rtmp-container
    build:
      context: rtmpServer
      dockerfile: dockerfile
    image: liboost/backend-rtmp-server
    env_file: .env
    ports:
      - 8000:8000
      - 1935:1935
    networks:
      - backend-bridge

networks:
  backend-bridge:
    driver: bridge
    name: media-server

```

env_file 을 통해서 .env 의 경로를 지정해줄 수 있다.