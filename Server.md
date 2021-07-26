# CVLab GPU Server

## GPU Server

CVLab Server는 산학기술관에 위치한 워크스테이션으로 학교외부에서는 지정된 주소와 지정된 포트로만 접속할 수 있습니다.
지정된 주소와 포트는 관리자에게 문의하여 확인해주세요.

만약 학교 외부에서 지정된 포트외 다른 포트를 사용하고자 한다면 한양대학교 정포통신처에서 제공하는 [VPN](VPN) 서비스를 이용할 수 있습니다.

### 계정과 관리자 정책

연구실 사용자는 사용에 제한이 없는 관리자 계정을 발급받을 수 있습니다. 새로 계정을 생성하려면 서버 관리자에게 문의해주세요.

### 저장공간 정책

유저 홈 디렉토리`/home/$USER`는 SSD위에 위치하기 때문에 용량이 크게 자유롭지 않습니다. 따라서 데이터세트나 네트워크 체크포인트의 경우에는 데이터 디렉토리`/data`나 `/data2/`에 저장하면 됩니다.

일괄성을 위해 `/data/$USER` 디렉토리를 생성하신 후 `~/datasets` 와 같이 링킹을 하셔 사용하시면 되겠습니다.
```
ln -s /data/$USER ~/datasets
```

다수가 사용할 수 있는 공유 데이터나 일반적으로 사용되는 커다란 데이터세트의 경우 공유 데이터 디렉토리`/data/shared` 에 저장할 수 있습니다. 먼저 데이터세트를 받기전에 다른 사람의 데이터세트들과 공유 데이터 디렉토리를 확인하시어 중복되지 않도록 부탁드립니다.

#### 저장공간 확인

`df -h` 명령어를 통해 다음과 같이 서버 전체 저장공간의 용량을 확인할 수 있습니다. 
```
Filesystem      Size  Used Avail Use% Mounted on
udev             63G     0   63G   0% /dev      
tmpfs            13G  2.7M   13G   1% /run      
/dev/sda2       439G  357G   61G  86% /         
tmpfs            63G  9.1M   63G   1% /dev/shm  
tmpfs           5.0M  4.0K  5.0M   1% /run/lock 
tmpfs            63G     0   63G   0% /sys/fs/cgroup    
/dev/loop0       56M   56M     0 100% /snap/core18/2066 
/dev/loop1       45M   45M     0 100% /snap/aria2c/9    
/dev/loop2      111M  111M     0 100% /snap/cmake/912   
/dev/loop4      100M  100M     0 100% /snap/core/11316  
/dev/loop3      100M  100M     0 100% /snap/core/11187  
/dev/loop5      111M  111M     0 100% /snap/cmake/888   
/dev/loop6       56M   56M     0 100% /snap/core18/2074 
/dev/sdc        3.6T  890G  2.6T  26% /data2            
/dev/sdb1       2.0T  1.8T   88G  96% /data             
tmpfs            13G     0   13G   0% /run/user/0       
tmpfs            13G     0   13G   0% /run/user/1014    
tmpfs            13G     0   13G   0% /run/user/1000
```
유저 홈 디렉토리 `/home/&USER`가 위치하는 루트(`/`) 디렉토리의 용량을 확인한 뒤, 부족한 경우에는 불필요한 파일들을 삭제하시거나, `/data/&USER`나 `/data2/&USER` 디렉토리로 이동해주시면 되겠습니다.

##### 별도의 특별한 저장공간

- `/data/shared`
    공용 데이터셋 디렉토리
- `/data/docker`
    도커 시스템 디렉토리
- `/data/*-workspace`
    워크스페이스 디렉토리`/data/*-workspace`는 방문자 도커 계정을 위한 데이터 디렉토리로 임의로 삭제하시거나 수정하시지 마세요.

### GPU 사용 정책

다수의 사용자가 같이 사용하는 서버이니 자원을 사용할 때 주의하세요. 또한 자원을 점유할때 서버 사용기록`googledrive://연구실 장비, 네트워크 관련/딥러닝 서버 사용 일지`에 기록해주세요.

스크립트를 실행할때 특정 GPU만 활성시키는 방법은 다음과 같습니다.
```
CUDA_VISIBLE_DEVICES=0 python main.py               # 0번 GPU 활성화
CUDA_VISIBLE_DEVICES=6,7 python main.py --dataset ~ # 6, 7번 GPU 활성화
```

GPU가 점유중인지는 `nvidia-smi`로 확인하거나 `서버주소:8866` 으로 확인할 수 있습니다.

### 네트워크

서버는 학교 내부의 인트라넷에 독립된 망에 연결되어있습니다. 학내에서는 접속이 자유롭지만, 학교 외부에서는 지정된 포트 이외는 사용할 수 없습니다. 이를 사용하기 위해서는 VPN을 사용하여 접속해야 합니다. 관련 항목을 확인하고 사용해주세요.

자세한 서버 네트워크 설정 정보는 [해당 문서](https://docs.google.com/document/d/15G1Xq5sblB-nKtnvMWoVshdbo5NvA7RN8vywxd-ubIg/edit)를 확인해주세요.

#### 학교외부에서 연구실 데스크탑 접속

학교 외부에서는 학교 내부의 네트워크를 제한적 환경에서만 이용할 수 있습니다.
포트포워드를 사용해서 학교 외부에서 연구실 서버로, 연구실 서버에서 연구실 개인 컴퓨터로 두번에 걸쳐 접속할 수 있습니다.

연구실에서 사용하는 공유기에서 포트포워드를 설정한다면 해당 공유기의 외부 IP 주소(고정 IP)와 해당 포트로 서버에서 연구실 공유기로 접근이 가능합니다.
```
LOCAL>> ssh $SERVER_IP -p $SERVER_PORT
SERVER>> ssh $LAB_IP -p $USER_PORT
USERPC@LAB>> 
```

#### 서버에서 PyCharm, JupyterNotebook 사용하기

PyCharm의 Professional버전은 remote debugger를 사용할 수 있습니다. 이는 서버의 자원을 로컬환경에서 디버깅 할 수 있음을 의미합니다. 다음을 사용하기 위해서는 PyCharm에서 아래의 과정을 순서대로 진행하세요.

*PyCharm에서 설정*
1. `Preferences - Project Interpreter - Add`를 눌러 새 인터프리터 추가 다이얼로그를 띄우십시오.
2. 오른쪽 목록에서 `SSH Interpreter`를 선택하세요.
3. Host에 `$SERVER_IP`, Port에 `$SERVER_PORT`, Username에 `$USER`를 각각 입력하세요.
4. Password를 입력하세요.
5. Interpreter를 선택하세요. 기본 파이썬이나 conda 파이썬등 자신이 설치한 파이썬 파이너리를 선택하면 됩니다.
6. 원하는 프로젝트에서 해당 Interpreter를 선택하면 서버에서 디버깅을 할 수 있습니다.

*이 연결은 ssh를 지정된 포트를 사용하므로 학교 외부에서도 사용할 수 있습니다.*

*Jupyter Notebook 설정*
Jupyter notebook은 연구에 적합한 interactive 환경을 제공합니다. 서버포트는 공용이므로 기본으로 제공되는 `8888`보다 `7777`이나 `7888`같은 다른 포트를 사용하시는걸 권장합니다.

학교 내부에서 접속할때는 모든 포트를 자유롭게 사용할 수 있지만 학교 외부에서 접속할때는 `$SERVER_PORT`를 제외한 포트는 사용할 수 없습니다. 따라서 만약 `7777`로 열린 jupyter notebook에 학교외부에서 접속하기 위해서는 ssh foward를 사용해야합니다.

다음 명령에서 `-L`이 `7777`포트를 `localhost:7777`로 포워딩하는 옵션입니다.
```
ssh $USER@$SERVER_IP -p $SERVER_PORT-L 7777:localhost:7777
```

이렇게 접속하고 나면 `localhost:7777`로 학교 외부에서도 노트북을 접속할 수 있습니다.

#### 파일 전송

`scp`나 `rsync` 사용해서 로컬과 서버 내부의 파일을 전송할 수 있습니다. 폴더를 전송할 경우 `-r` 옵션을 추가하시기 바랍니다.

- 가져오기

`scp -P $SERVER_PORT $USER@$SERVER_IP:{보낼 위치} {가져올 위치}`

- 내보내기

`scp -P $SERVER_PORT {보낼 위치} $USER@$SERVER_IP:{가져올 위치}`


## Spec

서버의 사양은 다음과 같습니다.

```
Processor: Intel(R) Xeon(R) Silver 4110 8C16T 11MB @ 2.10GHz x2
Board: C621 chipset GIGABYTE
Memory: 128GB (2133MHz PC3 17000 ECC REG 16GB x8)
GPU: TITAN Xp vram 12GB x8
Network: 10Gb/s BASE-T LAN ports x2 (using single 100Mb/s)
Disk: 
    /: 480GB SSD (Intel S4500 Series 2.5" SATA 6Gb/s TLC x1)
    /data: 3.6TB HDD (900GB 2.5" 10000rpm SAS 128M x4)
Power: 2000W x2 (redundant 80 PLUS)
    - CPU: 205W x2
    - GPU: 250W x8
```

## Contacts

서버 관련 연락처

- 전기실: `02-2220-0146`
    전력/배선 문제
- 인프라실: `02-2220-1427`
    네트워크 문제
- 서버 QA: 
    - 56 서버 하드웨어 문제: `010-2075-7232`
    - 57 서버 하드웨어 문제: `010-3193-1490`
