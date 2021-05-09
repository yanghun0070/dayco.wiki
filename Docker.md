# Docker Container 명령어

`docker -v` : 도커 엔진 버전 확인

dokcer run 명령어를 입력 시에 `ubuntu:14.04` 이미지가 로컬 엔진에 존재하지 않으면, 도커 허브에서 자동 이미지를 내려받을 수 있다.
dokcer run 명령어로 컨테이너를 생성할 때, `-i` 옵션으로 상호 입출력을 `-t` 옵션으로 tty 를 활성화해서 배시(bash) 셸을 사용하도록 컨테이너를 설정할 수 있다.
`docker run -i -t ubuntu:14.04`

도커 공식 이미지 저장소에서 `centos:7` 이미지를 내려받을 때 사용한다.
`docker pull centos:7`

`docker images` 명령어 : 도커 엔진에 존재하는 이미지 목록을 출력한다.

컨테이너를 생성할 때는 run 명령어가 아닌 create 명령어를 사용할 수 있다. 
`centos:7` 이미지로 컨테이너를 생성한다.
`--name` 옵션에는 컨테이너의 이름을 설정한다.
`docker create -i -t --name mycentos centos:7`

- `docker start` : 컨테이너 시작 명령어 
- `docker attach` : 컨테이너를 시작하고 내부로 들어가는 명령어
- `docker run` : `docker pull(이미지가 없을 때)` -> `docker create` -> `docker start` -> `docker attach(-i, -t 옵션을 사용했을 때) 
- `docker create` : `docker pull(이미지가 없을 때)` -> `docker create`

컨테이너 이름 대신 ID 를 쓸 수 있다.

- `docker ps` : 컨테이너 목록 확인
모든 컨테이너를 출력하려면 `-a` 옵션을 추가한다. 
컨테이너의 상태는 STATUS 항목에서 확인할 수 있다. (Exited : `...` 는 정지된 상태, Up : `..` 실행중인 상태)

`docker inspect mycentos | grep Id` 
컨테이너에게 자동으로 할당되는 고유한 ID 이다. `docker inspect` 명령어를 사용하면 전체 ID를 확인할 수 있다.

`CONTAINER ID` : 컨테이너에서 자동으로 할당되는 고유한 ID
`IMAGE`  : 컨테이너를 생성할 때 사용된 이미지의 이름
`COMMAND` : 컨테이너가 시작될 때 실행될 명령어이다. 커맨드는 대부분의 이미지에 미리 내장되어 있기 때문에 별도의 설정할 필요 없다. `/bin/bash` 라는 커멘드가 내장되어 있다.
`docker run -i -t ubuntu:14.04 echo hello world!` 컨테이너는 실행될 때마다 "echo hello world!" 를 실행한다.
`STATUS` : 컨테이너의 상태를 나타내며, 컨테이너가 실행중임을 나타내는 'Up', 종료된 상태인 'Exited', 일시 중지된 상태인 'Pause' 등이 있다.
`PORTS` : 컨테이너가 개방한 포트와 호스트에 연결한 포트를 나열한다.

- `docker rename 변경되기 전 변경된 후` : 컨테이너 이름을 변경할 수 있다.
- `docker rm 컨테이너 명` : 컨테이너를 삭제
- `docker container prune` : prune 명령어를 입력해서 모든 컨테이너를 삭제할 수 있다.
아래와 같이 삭제 가능
`docker ps -a -q`
 `-a` 는 컨테이너 상태와 관계없이 모든 컨테이너를, `-q` 는 컨테이너의 ID 만 출력하는 역할을 한다.
`docker stop $(docker ps -a -q)`
`docker rm $(docker ps -a -q)`


`docker run -i -t -p 3306:3306 -p 192.168.0.100:7777:80 ubuntu:14.04`
`-p` 옵션을 사용하면 바인딩할 IP와 PORT 를 명시할 수 있다.
컨테이너 생성해 내부로 들어오면 다음과 같은 명령어를 차례로 입력해 아파치 웹 서버를 설치할 수 있다.
```
apt-get update
apt-get install apache2 -y
service apache2 start
```
아파치 웹서버의 설치 및  실행이 완료되면 [도커 엔진 호스트의 IP]:80 으로 접근한다.

