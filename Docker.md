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

## Docker run 명령어 
`docker run -i -t -p 3306:3306 -p 192.168.0.100:7777:80 ubuntu:14.04`
`-p` : 바인딩할 IP와 PORT 를 명시할 수 있다.
컨테이너 생성해 내부로 들어오면 다음과 같은 명령어를 차례로 입력해 아파치 웹 서버를 설치할 수 있다.
```
apt-get update
apt-get install apache2 -y
service apache2 start
```
아파치 웹서버의 설치 및  실행이 완료되면 [도커 엔진 호스트의 IP]:80 으로 접근한다.

`-d` 옵션 : Detached 모드로 컨테이너를 실행한다. Detached 모드는 컨테이너를 백그라운드에서 동작하는 애플리케이션으로써 실행하도록 설정한다.
`-i` 옵션 : 상호 입출력
`-t` 옵션 : tty 를 활성화해서 배시(bash) 셸을 사용하도록 컨테이너를 설정
`-e` 옵션 : 컨테이너의 내부의 환경변수를 설정할 수 있다. 리눅스에서 환경변수를 확인하는 가장 간단한 방법은 `echo ${ENVIRONMENT_NAME}`

`docker exec -i -t wordpressdb /bin/bash`
exec 명령어릉 이용하여 컨테이너 내부의 쉘을 사용할 수 있다. mysql 컨테이너 내부에 `/bin/bash` 프로세스를 실행하고 `-i -t` 옵션을 사용하여 배시 셸을 쓸 수 있도록 유지한다.
`docker exec -i -t wordpressdb ls /` 

`--link` 옵션 : A 컨테이너에서 B 컨테이너로 접근하는 방법 중 가장 간단한 것은 NAT 로 할당받는 내부 IP를 쓰는 것이다. 
B 컨테이너의 IP가 `172.17.0.3` 이라면 A 컨테이너는 이 IP를 써서 B 컨테이너에 접근할 수 있다. 
그러나 도커 엔진은 컨테이너에게 내부 IP를 172.17.0.2, 3, 4 ... 와 같이 순차적으로 할당할 수 있다. 이는 컨테이너가 시작할 때마다 재할당하는 것으므로 매번 변경되는 컨테이너의 IP 로 접근하기는 어렵다.

## Docker 볼륨
host 볼륨 공유
```
docker run -d 
--name wordpressdb_hostvolume \
-e MYSQL_ROOT_PASSWORD=password \
-e MYSQL_DATABASE=wordpress \
-v /home/wordpress_db: /var/lib/mysql \
mysql:5.7
```

```
docker run -d 
--name wordpressdb_hostvolume \
--link wordpressdb_hostvolume:mysql \
-p 80 \
wordpress
```
워드프레스 컨테이너에 `-p` 옵션으로 컨테이너의 80 포트를 외부에 노출했으므로, docker ps 명령어에서 확인한 wordpressdb_hostvolume 컨테이너의 호스트 포트로 워드프레스 컨테이너에 접속할 수 있다.

`--volumes-from` 옵션을 설정하면 -v 또는 --volume 옵션을 적용한 컨테이너의 볼륨 디렉터리를 공유할 수 있다.

`docker volume create` : `docker volume create --name myvolume` 볼륨을 생성
`docker volume ls` : 생성된 볼륨을 확인

```
docker run -i -t --name myvolume_1 \
-v myvolume:/root/ \
ubuntu:14.04
```

`[볼륨의 이름]:[컨테이너의 공유 디렉터리]`

## 도커 네트워크 구조

도커는 컨테이너에 내부 IP를 순차적으로 할당하며, 이 IP는 컨테이너를 재시작할 때마다 변경될 수 있다.
이 IP는 컨테이너를 재시작할 때마다 변경될 수 있다.
이 내부 IP는 도커가 설치된 호스트, 즉 내부 망에서만 쓸 수있는 IP 이므로 외부와 연결될 필요가 있다.
이 과정은 컨테이너를 시작할 때마다 호스트에 veth.. 라는 네트워크 인터페이스를 생성함으로써 이뤄진다.
도커는 각 컨테이너에 외부와의 네트워크를 제공하기 위해 컨테이너마다 가장 네트워크 인터페이스를 호스트에 생성하며 이 인터페이스의 이름은 veth 로 시작한다.
veth 인터페이스는 사용자가 직접 생성할 필요는 없으며 컨테이너가 생성될 때 도커 엔진이 자동으로 생성

- veth 에서 v 는 virtual 을 뜻한다. 즉, virutal eth 라는 의미이다.

출력 결과에서 eth0 은 공인 IP 또는 내부 IP 가 할당되어 실제로 외부와 통신할 수 있는 호스트의 네트워크 인터페이스 이다.
veth 로 시작하는 인터페이스는 컨테이너를 시작할 때 생성되었으며, 각 컨테이너의 eth0 로 연결됬다.

veth 인터페이스 뿐 아니라 docker0 이라는 브리지도 존재하는데 docker0 브리지는 각 veth 인터페이스와 바인딩돼 호스트의 eth0 인터페이스와 이어주는 역할을 한다.
즉, 컨테이너와 호스트의 네트워크는 아래 그림과 같이 구성이다.

- 참고자료
https://watch-n-learn.tistory.com/26

`brctl show docker0` brctl 명령어를 이용해 docker0 브리지에 veth 이 실제로 바인딩됐는 지 알 수 있다.
`docker network ls` 명령어로 네트워크 목록을 확인할 수 있다. 
`docker network inspect bridge` 명령어를 이용하면 네트워크의 자세한 정보를 볼 수 있다.


### 브리지 네트워크
### 호스트 네트워크
### 논 네트워크
### 컨테이너 네트워크
### 브리지 네트워크와 --net-alias



## 컨테이너 자원 할당 제한
`docker inspect rsyslog` 
```
run 명령어에서 설정된 컨테이너의 자원 제한을 변경하려면 update 명령어를 사용한다.
docker update --cpuset-cpus=1 centos ubuntu
```

### 컨테이너 메모리 제한
```
docker run -d \
--memory="1g" \
--name memory_1g \
nginx
```
```
docker inspect memory_1g | grep "Memory"
"Memory" : 107341824
```
```
docker run -d  --name memory_4m \
--memory="4m" \
mysql:5.7
```
```
docker run -it --name swap_500m \
--memory=200m \
--memory-swap=500m \
ubuntu:14.04
```

### 컨테이너 CPU 제한

`--cpu-shares` 
`stress --cpu 1`

