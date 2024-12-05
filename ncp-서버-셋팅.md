1. SSH 설정
    1. 비밀번호 로그인 false
    2. pem key 로그인 true
    3. root 로그인 false

`/etc/ssh/sshd_config`

1. Let’s Encrypt SSL 인증서

https://www.owl-dev.me/blog/42

1. yarn berry, node 설치
    1. corepack enable
    2. yarn 4.5.1

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash

export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm

source ~/.bashrc

nvm install 18.20.4

corepack enable
corepack prepare yarn@4.5.1 --activate

```

sudo useradd -m hoeeeeeh

sudo passwd hoeeeeeh

sudo usermod -aG sudo hoeeeeeh

pem 키에 해당하는 public key 생성해서 서버 `~/.ssh/authorized_keys` 에 등록

```bash
ssh-keygen -y -f private_key.pem 
cat public_key.pub >> ~/.ssh/authorized_keys
```

nginx 설정

```bash
sudo openssl dhparam -out /etc/nginx/ssl/dhparams.pem 2048
sudo chmod 600 /etc/nginx/ssl/dhparams.pem

```

docker-compose 명령어에 한해서 호스트에 sudoers 권한 주기

```bash
#docker compose 경로 확인
which docker-compose
# /usr/bin/docker-compose
which docker
# **/usr/bin/docker**

# sudo visudo 명령어를 통해서 /etc/sudoers 파일 수정
sudo visudo

hoeeeeeh ALL=(ALL) NOPASSWD: /usr/bin/docker-compose, /usr/bin/docker
```

backend 서비스 자동 배포 스크립트

```bash
#!/bin/bash

  docker_services=("backend-rtmp-server" "backend-main-server")

  for service in "${docker_services[@]}"
  do
  sudo docker-compose stop $service
  sudo docker-compose rm -f $service

  sudo docker-compose pull $service
  sudo docker-compose up -d --no-deps $service

  if [ $? -eq 0 ]; then
  echo "Service $service started successfully."
  else
  echo "Failed to start the service $service."
  exit 1
  fi
  done

  sudo docker image prune -f
```

```bash
#!/bin/bash

  docker_services=("nginx")

  for service in "${docker_services[@]}"
  do
  sudo docker-compose stop $service
  sudo docker-compose rm -f $service

  sudo docker-compose pull $service
  sudo docker-compose up -d --no-deps $service

  if [ $? -eq 0 ]; then
  echo "Service $service started successfully."
  else
  echo "Failed to start the service $service."
  exit 1
  fi
  done

  sudo docker image prune -f
```

IaC