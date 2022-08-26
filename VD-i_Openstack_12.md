# Openstack - Wallaby ( Kolla-Ansible )

## 기본요구사항

### 운영체제
-  OS : Ubuntu 20.04.3 LTS
-  Kernel : 5.4.0-113-generic

### Openstack
-  Wallaby : Kolla-ansible 중 출시 후 1년 이상 경과하여 안정성을 기대할 수 있는 버전

### Kolla-ansible
-  ansible : 2.9
-  kolla-ansible : stable/wallaby


## 사전준비
### Bond 인터페이스 구성
-  Kolla-ansible 로 배포하는 경우 인터페이스명을 지정합니다. 이 때 인터페이스 이름이 장비별로 다르면 배포가 되지 않기 때문에 bond 인터페이스를 생성해서 할당합니다.

   \# Example
```
   MGMT – bond0
   External – bondex
   API – bond10
   Tunnel – bond20
   CephCluster – bond30
```


### OS 환경 설정
---
**# root 비밀번호 설정 후, root로 접속**
```
sudo passwd root
```

**# 방화벽 해제**
```
ufw disable
```

**# ssh root 접속 허용**
```
sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/g' /etc/ssh/sshd_config

systemctl restart sshd
```

**# 호스트네임 설정**
```
hostnamectl set-hostname “HOSTNAME”
```

**# 관련 패키지 및 유틸리티 설치**
```
apt-get update -y
apt-get install -y vim wget curl net-tools git tmux tcpdump ifenslave ethtool
```

**# Domain-Query 서비스 중지 및 비활성화**
```
systemctl stop systemd-resolved.service
systemctl disable systemd-resolved.service
rm -rf /etc/resolv.conf
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

**# 호스트 파일 수정**
```
cat > /etc/hosts <<EOF
10.10.20.11 deploy
10.10.20.12 control1
10.10.20.13 control2
10.10.20.14 network1
10.10.20.15 compute1
10.10.20.16 compute2
10.10.20.17 storage1
10.10.20.18 storage2
10.10.20.19 storage3
EOF
```
---


### 배포 서버의 공개키 배포
-  Deploy Node에서 Kolla-Ansible의 모든 Node에 대해 공개키를 등록하여 비밀번호 입력 없이 SSH 접속할 수 있도록 설정합니다.


## 물리서버 구성


![](media/image9.png)



## 배포(Deploy) 서버 구성
-  시스템 패키지와의 충돌을 피하기 위해, Python 가상 환경을 사용하여 설치합니다.
-  `pip install -U pip` 또는 `pip install --upgrade pip` 명령을 실행하지 않으면, 아래 ansible 설치에 실패하므로 주의합니다.
```
apt install python3-dev libffi-dev gcc libssl-dev -y

apt install python3-venv -y

python3 -m venv /path/to/venv

source /path/to/venv/bin/activate

pip install -U pip                                        

pip install git+https://github.com/ansible/ansible.git@stable-2.9
```

### Kolla-Ansible 설치
```
pip install git+https://opendev.org/openstack/kolla-ansible@stable/wallaby

sudo mkdir -p /etc/kolla

sudo chown $USER:$USER /etc/kolla

cp -r /path/to/venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla

cp /path/to/venv/share/kolla-ansible/ansible/inventory/* /root/
```

### Inventory 파일 수정
-  아래 6개 필드에 실제 호스트네임을 기재합니다.
```
[control]
labvdi-control1
labvdi-control2
labvdi-control3
```
```
[network]
labvdi-control1
labvdi-control2
labvdi-control3
```
```
[compute]
labvdi-compute1
labvdi-compute2
```
```
[monitoring]
labvdi-deploy
```
```
[storage]
labvdi-storage1
labvdi-storage2
labvdi-storage3
```
```
[deployment]
labvdi-deploy
```

-  inventory 파일이 등록된 호스트에 대해, 아래 명령어로 통신을 확인합니다.
```
~# ansible -i ~/multinode_test all -m ping
```

```
(venv) root@labvdi-deploy:~# ansible -i ~/multinode_test all -m ping

[WARNING]: Invalid characters were found in group names but not replaced, use -vvvv to see details

labvdi-storage2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

labvdi-storage3 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

labvdi-storage1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

labvdi-control2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

labvdi-control1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

labvdi-deploy | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

labvdi-compute2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

labvdi-control3 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

labvdi-compute1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

### passwords.yml 생성
- 아래 명령으로 `/etc/kolla/passwords.yml` 파일을 생성합니다. 패스워드는 랜덤으로 자동생성된다.
- 수기 입력이 필요한 비밀번호는 비밀번호 작성규칙에 맞는 문자열을 사용하여 자동생성된 비밀번호를 대체합니다

```
~# kolla-genpwd
```
---
\# /etc/kolla/passwords.yml

\# line : 125
database_password:

\# line : 141
grafana_admin_password:

\#line: 156
keystone_admin_password:

---


### Octavia 인증서 생성
-  Octavia에서 amphora 인스턴스에 접속할 수 있는 ssl 인증서를 생성합니다.
```
~# kolla-ansible octavia-certificates
```

### globals.yml 구성
-  원본파일 :
   /path/to/venv/share/kolla-ansible/etc_examples/kolla/globals.yml
-  packstack 기준으로 보면 answer.txt 파일의 역할이다. 수정하면 손이 많이 가므로 아래의 파일 기반으로 작업합니다
```
kolla_base_distro: "ubuntu"
kolla_install_type: "source"
openstack_release: "wallaby"
kolla_internal_vip_address: "10.10.20.30"

# Openstack Dashboard IP / OpenstackAPI Public IP
kolla_external_vip_address: "10.120.0.30"
network_interface: "bond20"
kolla_external_vip_interface: "bond10"
api_interface: "bond20"
neutron_external_interface: "bondex"
tunnel_interface: "bond30"
neutron_plugin_agent: "openvswitch"
neutron_ipam_driver: "internal"
octavia_network_interface: "bond10"
enable_neutron_provider_networks: "no"
enable_container_healthchecks: "yes"
default_container_healthcheck_interval: 30
default_container_healthcheck_timeout: 30
default_container_healthcheck_retries: 3
default_container_healthcheck_start_period: 5
enable_openstack_core: "yes"
enable_haproxy: "yes"
enable_keystone: "yes"
enable_mariadb: "yes"
enable_memcached: "yes"
enable_neutron: "yes"
enable_nova: "yes"
enable_central_logging: "yes"
enable_glance: "yes"
enable_cinder: "yes"
enable_cinder_backup: "yes"
enable_rabbitmq: "yes"
enable_fluentd: "no"
enable_prometheus: "no"
enable_grafana: "yes"
enable_heat: "no"
enable_horizon: "yes"
enable_octavia: "yes"
enable_kibana: "no"
enable_elasticsearch: "no"
enable_swift: "no"
enable_chrony: "yes"
keystone_token_provider: 'fernet'
keystone_admin_user: "admin"
keystone_admin_project: "admin"
nova_compute_virt_type: "kvm"
nova_console: "novnc"
prometheus_port: "9283"
prometheus_node_exporter_port: "9099"
enable_prometheus_server: "yes"
enable_prometheus_alertmanager: "yes"
enable_prometheus_node_exporter: "yes"
enable_prometheus_cadvisor: "yes"
enable_prometheus_haproxy_exporter: "yes"
enable_prometheus_mysqld_exporter: "yes"
enable_prometheus_ceph_mgr_exporter: "yes"
enable_prometheus_openstack_exporter: "yes"
enable_prometheus_libvirt_exporter: "yes"
enable_horizon_octavia: "yes"
octavia_auto_configure: "yes"
octavia_certs_country: KR
octavia_certs_state: Seoul
octavia_certs_organization: OpenStack
octavia_certs_organizational_unit: Octavia
octavia_amp_flavor:
  name: "amphora"
  flavorid: 100
  is_public: no
  vcpus: 2
  ram: 2048
  disk: 5
octavia_amp_network:
  name: lb-mgmt-net
  provider_network_type: "vxlan"
  shared: true
  subnet:
    name: lb-mgmt-subnet
    cidr: "{{ octavia_amp_network_cidr }}"
    no_gateway_ip: no
    enable_dhcp: "yes"
    gateway_ip: "20.0.0.1"
    allocation_pool_start: "20.0.0.101"
    allocation_pool_end: "20.0.0.200"
octavia_amp_network_cidr: "20.0.0.0/24"
octavia_amp_image_tag: "amphora"
octavia_loadbalancer_topology: "ACTIVE_STANDBY"
external_ceph_cephx_enabled: "yes"
glance_backend_ceph: "yes"
cinder_backend_ceph: "yes"
nova_backend_ceph: "no"
ceph_glance_keyring: "ceph.client.glance.keyring"
ceph_glance_user: "glance"
ceph_glance_pool_name: "images"
ceph_cinder_keyring: "ceph.client.cinder.keyring"
ceph_cinder_user: "cinder"
ceph_cinder_pool_name: "volumes"
ceph_cinder_backup_keyring: "ceph.client.cinder-backup.keyring"
ceph_cinder_backup_user: "cinder-backup"
ceph_cinder_backup_pool_name: "backups"
cinder_backup_driver: "ceph"
ceph_nova_keyring: "ceph.client.cinder.keyring"
```


### OverCloud 필수 패키지 배포
-  각 노드에 컨테이너를 실행하기 위한 런타임 (Docker) 패키지들을 배포합니다.
-  또한, 해당 배포를 통해 스토리지 노드에서 Ceph Cluster를 배포하기 위한 조건도 충족합니다.

```
~# kolla-ansible -i ~/multinode bootstrap-servers
```
   

### Ceph Cluster 구성
-  **Cephadm 으로 진행하는 배포작업은 Storage1 노드에서 진행합니다.**

#### Cephadm 패키지 설치 및 Ceph Cluster 배포
-  `globals.yml` 에 ceph 관련 설정이 있으므로, Overcloud에 openstack 배포 작업전에 ceph 관련 설정과 배포를 해주어야 합니다.
```
# Storage1
# Create /root/ceph.conf

[global]
public network = 10.10.30.0/24                           // Tunnel Network 대역
cluster network = 10.10.40.0/24                          // Cluster Network 대역
```

```
apt install -y cephadm
cephadm bootstrap --mon-ip 10.10.30.17 -c /root/ceph.conf --skip-monitoring-stack
cephadm shell -- ceph -s
```
-  배포완료 후에는 대시보드에 접속하여 패스워드를 수정합니다.

   https://10.10.30.17:8443
   
![](media/image10.png)


-  storage1에서 다른 스토리지 노드로 공개키를 배포합니다.
```
~# ssh-copy-id -f -i /etc/ceph/ceph.pub root@10.10.30.18
~# ssh-copy-id -f -i /etc/ceph/ceph.pub root@10.10.30.19
```

-  다른 스토리지노드를 Cluster에 등록합니다.
```
~# cephadm shell -- ceph orch host add storage1 10.10.30.17 \_admin
~# cephadm shell -- ceph orch host add storage2 10.10.30.18 \_admin
~# cephadm shell -- ceph orch host add storage3 10.10.30.19 \_admin
~# cephadm shell -- ceph orch host ls
~# cephadm shell -- ceph -s
```


#### Ceph OSD 생성
- Ceph DashBoard에 접속하여 좌측 Cluster 탭의 OSDs 항목을 클릭합니다.
- Create 버튼을 누르고 Primary devices 클릭합니다. 화면에 Storage 노드에 연결된 HDD, SSD 디스크들이 보이면 해당 디스크를 필터(Model명 필수)를 통해 선택하고 생성합니다.

![](media/image11.png)

![](media/image12.png)

#### Ceph Pool 생성
```
cephadm shell -- ceph osd pool create volumes       // Cinder-Volume용
cephadm shell -- ceph osd pool create images        // Glance용
cephadm shell -- ceph osd pool create backups       // Cinder-Backup용
cephadm shell -- rbd pool init volumes
cephadm shell -- rbd pool init images
cephadm shell -- rbd pool init backups
```


#### Ceph Pool Keyring 생성 및 Deploy 노드로 복사
```
mkdir -p ~/ceph-auth

cephadm shell -- ceph auth get-or-create client.glance mon 'profile rbd' osd 'profile rbd pool=images' mgr 'profile rbd pool=images'

cephadm shell -- ceph auth get-or-create client.cinder mon 'profile rbd' osd 'profile rbd pool=volumes, profile rbd-read-only pool=images' mgr 'profile rbd pool=volumes'

cephadm shell -- ceph auth get-or-create client.cinder-backup mon 'profile rbd' osd 'profile rbd pool=backups' mgr 'profile rbd pool=backups'

cephadm shell -- ceph auth get-or-create client.glance | tee ~/ceph-auth/ceph.client.glance.keyring

cephadm shell -- ceph auth get-or-create client.cinder | tee ~/ceph-auth/ceph.client.cinder.keyring

cephadm shell -- ceph auth get-or-create client.cinder-backup | tee ~/ceph-auth/ceph.client.cinder-backup.keyring

cat /etc/ceph/ceph.conf  | tee ~/ceph-auth/ceph.conf
```

**\# Deploy**
```
mkdir -p /etc/kolla/config/glance

mkdir -p /etc/kolla/config/cinder/cinder-volume

mkdir -p /etc/kolla/config/cinder/cinder-backup

mkdir -p /etc/kolla/config/nova
```

**\# Storage1**
```
scp ~/ceph-auth/ceph.conf deploy:/etc/kolla/config/glance/

scp ~/ceph-auth/ceph.client.glance.keyring deploy:/etc/kolla/config/glance/

scp ~/ceph-auth/ceph.conf deploy:/etc/kolla/config/cinder/

scp ~/ceph-auth/ceph.client.cinder* deploy:/etc/kolla/config/cinder/cinder-volume/

scp ~/ceph-auth/ceph.client.cinder* deploy:/etc/kolla/config/cinder/cinder-backup/

scp ~/ceph-auth/ceph.client.cinder.keyring deploy:/etc/kolla/config/nova/
```

#### glance.conf 생성
-  glance.conf의 경우, Deploy Node에서 별도로 생성해주어야 합니다

**\# /etc/kolla/config/glance/glance.conf**
```
[GLOBAL]
show_image_direct_url = True
```



## Kolla-Ansible Openstack container 배포
- 배포환경 사전 점검
```
~# kolla-ansible -i ~/multinode prechecks
```

- 배포
```
~# kolla-ansible -i ~/multinode deploy
```  



## Openstack CLI 설치
-  Kolla-ansible에는 openstack 클라이언트가 없으므로 직접 설치를 진행해야 합니다
-  설치는 아래 과정으로 진행합니다.

**\# Deploy Node**
```
source /path/to/venv/bin/activate

pip install python-openstackclient -c https://releases.openstack.org/constraints/upper/wallaby

kolla-ansible post-deploy

source /etc/kolla/admin-openrc.sh
```
-  설치 후 `/path/to/venv/bin/activate` 와  `/etc/kolla/admin-openrc.sh` 파일을 source 명령으로 import 하면 openstack 명령어를 사용할 수 있다.



## **Octavia 로드밸런서 구성**

### Amphora 이미지
-  Amphora 이미지는 빌드환경에 민감하므로 저장해둔 qcow2 이미지를 활용합니다.

>[!Reference] 
>**Amphora 이미지 Build**
>
>sudo apt -y install debootstrap qemu-utils git kpartx
>git clone https://opendev.org/openstack/octavia -b wallaby
>python3 -m venv dib-venv
>source dib-venv/bin/activate
>pip install diskimage-builder
>cd octavia/diskimage-create
>./diskimage-create.sh
>
>**Amphora 이미지 업로드**
>
>source /etc/kolla/octavia-openrc.sh
>openstack image create amphora-x64-haproxy.qcow2 \
>--container-format bare --disk-format qcow2 \
>--private --tag amphora --file amphora-x64-haproxy.qcow2 \
>--property hw_architecture='x86_64' --property hw_rng_model=virtio


### Amphora 인스턴스 라우팅 설정
- 로드 밸런서가 제대로 작동하려면 Compute 노드에서 VM으로 동작 중인 Amphora 인스턴스와 Control Node에서 컨테이너로 동작하는 Octavia 컨테이너간에 통신이 필요하다. 이를 위해 모든 Control Node에서 라우팅 설정을 해야 합니다.

   **# 가능하면 lb-mgmt-net 네트워크를 위한 전용 라우터를 생성합니다.**
   **# openstack network에 생성한 router IP는 10.104.41.211 이다.**
```
~# route add -net 20.0.0.0/24 gw 10.104.41.211
```
   

### 로드밸런서 생성
- Octavia 로드밸런서는 가용성존(AvailabilityZone)을 설정할 수 없다.  따라서 생성해야 하는 하이퍼바이저를 제외한 다른 하이퍼바이저는 비활성화한 후 진행합니다
- 접속하는 사용자의 실제 IP를 전달하기 위해서는 PROXY-PROTOCOL을 사용해야 하며 PROXY 헤더를 추가하기 위해서는 리스너를 CLI 로 생성해야 합니다. 따라서 먼저 로드밸런서만 생성합니다.
![](media/image13.png)


### 리스너 생성
```
openstack loadbalancer listener create --name tcp-80 --protocol TCP
--protocol-port 80 svdi-broker-lb

openstack loadbalancer pool create --name http-proxy-pool --lb-algorithm
SOURCE_IP --listener tcp-80 --protocol PROXY

openstack loadbalancer listener create --name tcp-443 --protocol TCP
--protocol-port 443 svdi-broker-lb

openstack loadbalancer pool create --name https-proxy-pool
--lb-algorithm SOURCE_IP --listener tcp-443 --protocol PROXY
```


### 멤버 추가

### 상태모니터 생성


## TroubleShooting

### Openstack AP
-  `/var/log/kollla` 하위의 Openstack AP에서 발생하는 에러 조치

**증상**
\# VM 비정상 종료
```
/var/log/kolla/nova-compute/novacomute.log

During _sync_instance_power_state the DB power_state (1) does not match the vm_power_state from the hypervisor (4). Updating power_state in the DB to match the hypervisor.
```

**원인**
- 

**조치**
```
/etc/kolla/config/nova/{HOSTNAME}/nova.conf 

kolla-ansible -i ~/multinode -t nova reconfigure 

[DEFAULT] 
sync_power_state_interval=-1
```


