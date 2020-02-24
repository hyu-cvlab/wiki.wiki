# CVLab GPU Server

## GPU Server

CVLab Server는 산학기술관에 위치한 워크스테이션으로 지정된 주소로 접속할 수 있습니다.
학교 외부에서는 지정된 포트외에서는 접근할 수 없습니다.
지정된 주소와 포트는 관리자에게 문의하여 확인해주세요.

서버의 사양은 다음과 같습니다.
```
Processor: Intel(R) Xeon(R) Silver 4110 @ 2.10GHz x2
Memory: 128GB
GPU: TITAN Xp vram 12GB x8
Disk: 
    /: 500GB SSD
    /data: 4TB HDD
```

### 계정과 관리자 정책

연구실 사용자는 사용에 제한이 없는 관리자 계정을 발급받을 수 있습니다. 새로 계정을 생성하려면 서버 관리자에게 문의해주세요.

### 저장공간 정책

유저 홈 디렉토리`/home/$USER`는 SSD위에 위치하기 때문에 용량이 크게 자유롭지 않습니다. 따라서 데이터세트나 네트워크 체크포인트의 경우에는 데이터 디렉토리`/data`에 저장하면 됩니다.

일괄성을 위해 `/data/$USER` 디렉토리를 생성하신 후 `~/datasets` 와 같이 링킹을 하셔 사용하시면 되겠습니다.
```
ln -s /data/$USER ~/datasets
```

다수가 사용할 수 있는 공유 데이터나 일반적으로 사용되는 커다란 데이터세트의 경우 공유 데이터 디렉토리`/data/shared` 에 저장할 수 있습니다. 먼저 데이터세트를 받기전에 다른 사람의 데이터세트들과 공유 데이터 디렉토리를 확인하시어 중복되지 않도록 부탁드립니다.

워크스페이스 디렉토리`/data/*-workspace`는 방문자 도커 계정을 위한 데이터 디렉토리로 임의로 삭제하시거나 수정하시지 마세요.

### GPU 사용 정책

다수의 사용자가 같이 사용하는 서버이니 자원을 사용할 때 주의하세요. 또한 자원을 점유할때 서버 사용기록`googledrive://연구실 장비, 네트워크 관련/딥러닝 서버 사용 일지`에 기록해주세요.

스크립트를 실행할때 특정 GPU만 활성시키는 방법은 다음과 같습니다.
```
CUDA_VISIBLE_DEVICES=0 python main.py               # 0번 GPU 활성화
CUDA_VISIBLE_DEVICES=6,7 python main.py --dataset ~ # 6, 7번 GPU 활성화
```

GPU가 점유중인지는 `nvidia-smi`로 확인하거나 `서버주소:8866` 으로 확인할 수 있습니다.

### 학교 외부에서 연구실 개인 컴퓨터로 접속

학교 외부에서는 학교 내부의 네트워크를 제한적 환경에서만 이용할 수 있습니다.
포트포워드를 사용해서 학교 외부에서 연구실 서버로, 연구실 서버에서 연구실 개인 컴퓨터로 두번에 걸쳐 접속할 수 있습니다.

연구실에서 사용하는 공유기에서 포트포워드를 설정한다면 해당 공유기의 외부 IP 주소(고정 IP)와 해당 포트로 서버에서 연구실 공유기로 접근이 가능합니다.
```
LOCAL>> ssh $SERVER_IP -p 8022
SERVER>> ssh $LAB_IP -p $USER_PORT
USERPC@LAB>> 
```

### PyCharm, JupyterNotebook 사용하기

PyCharm의 Professional버전은 remote debugger를 사용할 수 있습니다. 이는 서버의 자원을 로컬환경에서 디버깅 할 수 있음을 의미합니다. 다음을 사용하기 위해서는 PyCharm에서 아래의 과정을 순서대로 진행하세요.

*PyCharm에서 설정*
1. `Preferences - Project Interpreter - Add`를 눌러 새 인터프리터 추가 다이얼로그를 띄우십시오.
2. 오른쪽 목록에서 `SSH Interpreter`를 선택하세요.
3. Host에 `서버주소`, Port에 `8022`, Username에 `$USER`를 각각 입력하세요.
4. Password를 입력하세요.
5. Interpreter를 선택하세요. 기본 파이썬이나 conda 파이썬등 자신이 설치한 파이썬 파이너리를 선택하면 됩니다.
6. 원하는 프로젝트에서 해당 Interpreter를 선택하면 서버에서 디버깅을 할 수 있습니다.

*이 연결은 ssh를 8022포트로 사용하므로 학교 외부에서도 사용할 수 있습니다.*

*Jupyter Notebook 설정*
Jupyter notebook은 연구에 적합한 interactive 환경을 제공합니다. 서버포트는 공용이므로 기본으로 제공되는 `8888`보다 `7777`이나 `7888`같은 다른 포트를 사용하시는걸 권장합니다.

학교 내부에서 접속할때는 모든 포트를 자유롭게 사용할 수 있지만 학교 외부에서 접속할때는 8022를 제외한 포트는 사용할 수 없습니다. 따라서 만약 `7777`로 열린 jupyter notebook에 학교외부에서 접속하기 위해서는 ssh foward를 사용해야합니다.

다음 명령에서 `-L`이 `7777`포트를 `localhost:7777`로 포워딩하는 옵션입니다.
```
ssh $USER@$SERVER_IP -p 8022 -L 7777:localhost:7777
```

이렇게 접속하고 나면 `localhost:7777`로 학교 외부에서도 노트북을 접속할 수 있습니다.

## Guest Docker Container

CVLab Server에서는 Guest user를 위해 docker container를 제공합니다.
해당 기능은 연구실 외부 인원(학부생, 인턴 등)의 서버 접속을 위해 제공되는 기능입니다.

현재는 `nvidia/cuda:10.1-cudnn7-devel-ubuntu18.04` 이미지를 사용하고 있습니다. 해당 이미지는 CUDA10.1, cudnn7을 기본으로 제공하지만 각 컨테이너 내부에서 cudatoolkit, cudnn 패키지를 설치하여 원하는 CUDA, cudnn 버전을 맞출 수 있습니다.

### (관리자) 도커 설치하기

도커는 컨테이너 기반의 가상화 플랫폼입니다. 도커는 하나의 이미지로 여러개의 컨테이너를 띄워 격리된 공간에서 프로세스가 동작하도록 만들 수 있습니다. Nvidia CUDA를 사용하기 위해서는 Nvidia-docker를 설치해야합니다. 먼저 [도커 설치](https://docs.docker.com/install/linux/docker-ce/ubuntu/)를 질행한 후에 [Nvidia 도커 설치](https://github.com/NVIDIA/nvidia-docker)를 진행하십시오.

도커가 설치된 후에는 다음 명령이 정상적으로 실행되어야 합니다.
```
docker run hello-world
```

### (관리자) 도커 컨테이너 생성하기

Nvidia 도커는 컨테이너를 생성할때 GPU 사용 옵션을 추가해줄 수 있습니다. 자세한 내용은 [Nvidia docker#usage](https://github.com/NVIDIA/nvidia-docker#usage)를 참고하세요. 현재 서버에서는 다음과 같은 명령을 통해 컨테이너를 생성하고 있습니다.
```
docker run --runtime=nvidia -d -v /data/$WORKSPACE:/data -v /data/shared:/shared -p $PORT:8888 --name $WORKSPACE nvidia/cuda:10.1-cudnn7-devel-ubuntu18.04 tail -f /dev/null
```

옵션들은 다음과 같은 의미를 지닙니다.

- `v` shared volume을 의미합니다. 이는 도커 컨테이너 내부와 외부의 공용 저장공간으로 사용될 수 있습니다. 위의 옵션으로 컨테이너 내부의 `/data`와 `/shared` 볼륨이 각각 호스트의 `/data/$WORKSPACE`, `/data/shared`로 연결됩니다. `/data/$WORKSPACE`는 게스트 유저 개인 공간이며 `/shared`는 공용 데이터 공간입니다. 
- `p` port forwarding을 의미합니다. 8888은 jupyter의 포트이며 Guest user가 jupyter notebook을 정상적으로 사용할 수 있도록 포워딩 하고 있습니다. 호스트의 $PORT 포트에서 컨테이너 내부의 8888 포트로 매핑됩니다. 이 포트를 게스트 유저의 개인포트라고 부릅니다.
- `name` container의 이름을 의미합니다.
- `f` entry point를 의미합니다. 별다른 행동없이 컨테이너를 유지하기 위해 `/dev/null`을 실행합니다.

만약 다른 CUDA, cudnn버전의 컨테이너를 생성하고자 한다면 `nvidia/cuda:10.1-cudnn7-devel-ubuntu18.04` 부분을 원하는 이미지로 바꾸면 됩니다 (GPU를 사용하기 위해서는 nvidia/cuda에서 제공하는 이미지를 사용해야 합니다).

### (관리자) 도커 컨테이너 접속을 위한 게스트 계정

도커에 접속하기위해서는 도커 내부에서 ssh-server를 실행하고 외부에서 접속 가능하도록 포트를 열 수 있지만 보안상의 이유로 현재는 server를 gateway처럼 거치게 하도록 강제하고 있습니다. 따라서 Guest user를 위한 guest계정이 서버에 필요하고 이 계정은 도커에 접속하는 것 외에 다른 행동을 방지하려 했습니다. 따라서 현재 서버의 guest계정은 다음과 같은 `.bashrc` 프로파일을 가지고 있습니다. 다음 shell script는 guest계정이 로그인 된 후에 docker에 접속하는 것 외의 행동을 실행하면 강제로 연결을 종료합니다. 사용자는 username을 입력하면 docker container가 자동적으로 실행되게 됩니다.

`게스트 유저 -> CVLab Server -> Docker container -> 코드 실행!`

```
function exitfn() {
    trap SIGINT
    echo 'Goodbye!'
    exit
}

trap "exitfn" INT

read -p 'Username: ' username

WORKSPACE="$username-workspace"

while true; do
    if [ ! "$(
        docker ps -q -f name=$WORKSPACE)" ]; then
        if [ "$(docker ps -aq -f status=exited -f name=$WORKSPACE)" ]; then
            docker start $WORKSPACE
            echo "Wait until container response..."
        else
            echo "Not registered, contact to administrator."
            break
        fi
    else
        docker exec -it $WORKSPACE /bin/bash
        break
    fi
done

exit
```

### (관리자) 방문자 계정 관리

공유된 연구실 드라이브에는 서버 방문자문서가 정리되어 있습니다. 방문자 유저의 개인포트와 개인 저장소 위치는 적어서 관리하는게 좋습니다.

### (방문자) 서버 접속하기

ssh를 사용하여 서버에 접속할 수 있습니다. 다음 명령을 실행하세요.

```
ssh 서버주소 -p 서버포트 -l guest
```

guest계정의 비밀번호는 관리자에게 안내받을 수 있습니다. guest계정에 로그인하면 docker container에 접속하기 위한 유저 이름을 입력하게 됩니다. 유저 이름을 입력하면 사용자의 개인 컨테이너로 접속할 수 있습니다.

### (방문자) GPU 사용하기

`CUDA_VISIBLE_DEVICES=n`을 실행하려는 스크립트 앞에 붙여서 특정 GPU만 활성화 하도록 강제할 수 있습니다. 방문자는 7번부터 역순으로 사용해 나가는것을 권장합니다.

Docker continaer에 접속하면 `nvidia-smi`명령어를 사용하여 어떤 GPU가 사용중인지를 확인할 수 있습니다. GPU를 사용하기 전에 사용하려는 GPU가 비어있는지 먼저 확인하세요. `서버주소:8866` 포트에 접속하면 GUI환경에서 어떤 GPU가 사용중인지를 확인할 수 있습니다. 만약 학교 외부에서 이 페이지를 보고싶다면 먼저 `ssh 서버주소 -l guest -p 서버포트 -L 8866:localhost:8866`을 실행한 후 `localhost:8866`에 접속해서 해당 페이지를 확인할 수 있습니다.

### (방문자) PyCharm 사용하기

PyCharm의 Professional버전은 remote debugger를 사용할 수 있습니다. 이는 서버의 자원을 로컬환경에서 디버깅 할 수 있음을 의미합니다. 다음을 사용하기 위해서는 PyCharm에서 아래의 과정을 순서대로 진행하세요.

*도커 컨테이너 내부에서 ssh-server 실행*

0. 도커 컨테이너에 ssh를 사용하여 접속합니다.
1. `apt install openssh-server`를 실행하여 ssh server를 설치합니다.
2. `/etc/ssh/sshd_config` 파일에서 Port부분을 8888로 바꾸고 주석을 해제합니다
3. `/etc/init.d/ssh start`를 실행하여 ssh server를 실행합니다.
4. 도커 컨테이너의 접속을 해제하고 ssh를 실행할 때 `-L 개인포트:localhost:개인포트`를 추가하여 ssh 접속을 포워딩하세요.
5. 로컬에서 `ssh localhost -p 개인포트 -l root`를 실행해서 접속할 수 있어야합니다.

*PyCharm에서 설정*
1. `Preferences - Project Interpreter - Add`를 눌러 새 인터프리터 추가 다이얼로그를 띄우십시오.
2. 오른쪽 목록에서 `SSH Interpreter`를 선택하세요.
3. Host에 `localhost`, Port에 `개인포트`, Username에 `root`를 각각 입력하세요.
4. Password를 입력하세요.
5. Interpreter를 선택하세요. 기본 파이썬이나 conda 파이썬등 자신이 설치한 파이썬 파이너리를 선택하면 됩니다.
6. 원하는 프로젝트에서 해당 Interpreter를 선택하면 서버에서 디버깅을 할 수 있습니다.

*이 연결은 ssh로 포트가 포워딩되고 있을 경우에만 작동합니다.*

### (방문자) Jupyter notebook 사용하기

Jupyter notebook은 연구에 적합한 interactive 환경을 제공합니다. 서버에서 만들어진 컨테이너는 특정 포트가 열려있어 `8888`을 포워딩 하고 있어 학교 외부에서도 jupyter notebook을 사용할 수 있습니다. 학교내부망에서는 `서버주소:개인포트`로 주피터 노트북에 접속할 수 있습니다. 학교 외부에서는 `ssh 서버주소 -l guest -p 서버포트 -L 개인포트:localhost:개인포트`를 실행한 후 `localhost:개인포트`에 접속해서 jupyter notebook을 사용할 수 있습니다. 개인 포트는 관리자에게 물어보세요.

***방문자는 도커 컨테이너는 포트가 하나밖에 열려있지 않기 때문에 ssh서버나 jupyter notebook을 동시에 실행할 수는 없습니다.***

### (방문자) 파일 전송하기

`scp`를 사용해서 로컬 환경과 서버의 컨테이너 내부환경을 통신할 수 있습니다. 하지만 정책상 외부에서 컨테이너 내부로 접속할 수 있는 경로는 `/data`와 `/shared` 두곳 뿐 입니다. 따라서 파일을 외부로 전송하고자 한다면 먼저 파일을 컨테이너 내부에서 해당 경로 아래로 옴겨야 합니다. 그 다음 아래의 명령을 통해 파일을 외부로 전송하거나 외부에서 가져올 수 있습니다.

- 가져오기

`scp -P 서버포트 guest@서버주소:/data/$WORKSPACE/path/to/file {가져올 위치}`

- 내보내기

`scp -P 서버포트 {보낼 파일} guest@서버주소:/data/$WORKSPACE/path/to/file`


