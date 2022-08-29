# Openstack - Stein(Packstack)

[홈으로](Home.md)

## 사내 공용 네트워크 구축

### 기본 요구사항 | 운영체계

- Version : CentOS 7.9.2009
- Kernel : 3.10.0-1160.25.1.el7.x86_64

### 물리 서버 기본 구성 | All-in-one

![image3](media/image3.png)

### 물리 서버 기본 구성 | Multi-Node

![image4](media/image4.png)

### 가용-repository-설정 | Infra openstack

**Infra openstack : 10.104.61.5 (Centos7 VM)**
sftp로 접속하여 아래의 파일을 /root/ 로 가져옵니다

```bash
  set_vdi_repo.sh
  wget-1.14-18.el7_6.1.x86_64.rpm
```

wget 설치 이후 `set_vdi_repo.sh` 를 실행하면 리포지토리가 10.104.61.5로 설정됩니다

## OS환경 요구사항

Packstack 설치 배포를 위해서 방화벽 설정 및 파일 오픈 개수 등의 설정을 진행합니다.

\# `Packstack`은 최신 `leatherman` 패키지로 동작하지 않기 때문에 다운그레이드 합니다.
\# 목표 패키지 버전 : `leatherman-1.3.0-9.el7.x86_64`

```bash
~# yum downgrade -y leatherman
```

\# 설치작업에 방해되므로 `firewalld` 와 `selinux`를 비활성화하고 Openstack 환경은 NetworkManager를 사용하지 않으므로 비활성화 합니다

```bash
~# systemctl disable firewalld NetworkManager
~# systemctl stop firewalld NetworkManager
```

\# '임시적용'하는 경우는 `setenforce`, '영구적용'의 경우 `/etc/selinux/config` 파일을 수정합니다

```bash
~# setenforce 0
~# sed -i ‘s/ SELINUX=enforcing/SELINUX=disabled/’ /etc/selinux/config                                      
```

\# OS의 파일 오픈 개수 조정

```bash
~# vim /etc/security/limits.conf

root soft nofile 65535 
root hard nofile 65535
*    soft nproc unlimited
*    hard nproc unlimited
*    soft nofile 500000
*    hard nofile 500000
```

\# 설정 적용을 위해 재부팅

```bash
~# shutdown -r now
```

### Packstack으로 Openstack 설치 | 패키지 설치

```bash
~# yum install -y openstack-packstack
```

### Packstack으로 Openstack 설치 | answer.txt 파일 생성

```bash
~# packstack -gen-answer-file=./answer.txt
```

### Packstack으로 Openstack 설치 | answer.txt 파일 수정

```bash
# 다음의 항목들을 수정합니다.

# (공통) All-in-One / Multi-node
CONFIG_KEYSTONE_ADMIN_USERNAME=admin 
CONFIG_KEYSTONE_ADMIN_PW=\ **오픈스택 대시보드 패스워드**
CONFIG_DEFAULT_PASSWORD=sms980502!
CONFIG_CONTROLLER_HOST=10.104.102.110 
CONFIG_COMPUTE_HOSTS=10.104.102.110
CONFIG_NETWORK_HOSTS=10.104.102.110 
CONFIG_MARIADB_PW=sms980502!
CONFIG_NOVA_SCHED_CPU_ALLOC_RATIO=3.0 
CONFIG_NOVA_SCHED_RAM_ALLOC_RATIO=1.0
CONFIG_LBAAS_INSTALL=y 
CONFIG_NEUTRON_ML2_TYPE_DRIVERS=flat,vxlan 
CONFIG_NEUTRON_ML2_TENANT_NETWORK_TYPES=vxlan
CONFIG_NEUTRON_ML2_MECHANISM_DRIVERS=openvswitch 
CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=extnet:br-ex 
CONFIG_NEUTRON_OVS_BRIDGE_IFACES=br-ex:em1 CONFIG_NEUTRON_OVS_EXTERNAL_PHYSNET=extnet  CONFIG_NEUTRON_OVN_BRIDGE_MAPPINGS=extnet:br-ex 
CONFIG_PROVISION_DEMO=n                            

# Multinode                                                          
CONFIG_COMPUTE_HOSTS=10.104.102.16,10.104.102.17
CONFIG_NETWORK_HOSTS=10.104.102.13,10.104.102.14,10.104.102.15
CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=extnet:br-ex,physnet10:br-port
CONFIG_NEUTRON_OVS_BRIDGE_IFACES=br-ex:bond1,br-port:bond10
CONFIG_NEUTRON_OVS_BRIDGES_COMPUTE=br-port
CONFIG_NEUTRON_OVS_EXTERNAL_PHYSNET=extnet
CONFIG_NEUTRON_OVS_TUNNEL_IF=bond10
CONFIG_NEUTRON_OVS_TUNNEL_SUBNETS=192.168.10.0/24
CONFIG_NEUTRON_OVS_VXLAN_UDP_PORT=4789
CONFIG_NEUTRON_OVN_BRIDGE_MAPPINGS=extnet:br-ex
```

### Packstack으로 Openstack 설치 | packstack 실행

```bash
~# packstack -answer-file=./answer.txt
```

![image5a](media/image5a.png))

### Packstack으로 Openstack 설치 | 설치 후 옵션 수정

설치 완료된 이후 서비스들의 기본값으로는 사용이 불가하므로 아래와 같이 조정합니다.

Rabbitmq

```bash
~# vim /usr/lib/systemd/system/rabbitmq-server.service
```

>[Service]\
>LimitNOFILE=16384

Mariadb

```bash
~# vim /usr/lib/systemd/system/mariadb.service
```

>[Service]\
>LimitNOFILE=infinity  
>LimitMEMLOCK=infinity

### Ceph Cluster 구성

_TBD_

## High Availability 구성

### HA 구성도

![image5](media/image5.png)

### HA-Controller 구성

컨트롤러 HA는 두대의 컨트롤러 노드가 동일한 Conf 파일을 가지고 동일한 MariaDB 를 바라보며 오픈스택 서비스를 구동하고 pcsd 로 클러스터링하여 생성한 VIP를 가지고 Active-Stanby 형식으로 동작합니다.

성능과 안정성에 주의를 요하는 MariaDB, Rabbitmq, Keystone, Nova, Cinder, Neutron 의 주요서비스의 Endpoint 및 API 는 네트워크 노드에 별도 구성한 VIP와 HAPROXY 를 통하여 HA 환경을 구성합니다.

(검토) pcs/corosync/pacemaker 는 서비스 데몬 상태를 모니터링하고 제어할 수 있는데 현재 VIP 생성용도로만 쓰고 있으므로 keepalived만 적용하는 것이 더 가벼울 것으로 보인다.

### HA-Controller 구성 | Packstack

설치한 Controller 노드(이하 Control1)에서 `answer.txt` 파일을 복사한 후 기존 설치된 호스트 들을 `EXCLUDE_SERVERS`에 등록하고 Control1의 IP를 Control2 IP로 수정합니다

>EXCLUDE_SERVERS={먼저 설치한 모든 HOST_IP}
>CONFIG_CONTROLLER_HOST={추가한 컨트롤러 IP}

수정한 answer.txt 파일로 packstack 을 실행하여 Control2 를 설치합니다.

```bash
~# packstack -answer-file=./answer.txt
```

### HA-Controller 구성 | Memcached

**Service**:\
Keystone

**File**:\
`/etc/keystone/keystone.conf`

**Parameters**:

```bash
[cache] 
backend = oslo_cache.memcache_pool
enabled = True
memcache_servers = 10.10.20.11:11211,101020.11:11211
```

>다중화된 컨트롤러에서 캐시를 공유하여 인증정보를 공유합니다. 이렇게하면 401에러를 대부분 없앨 수 있습니다.

**Service**:\
Nova
Neutron

**File**:\
`/etc/nova/nova.conf`
`/etc/neutron/metadata_agent.ini`

**Parameters**:

```bash
memcache_servers=10.104.71.11:11211,10.104.71.12:11211
```

**Service**:\
Neutron
Cinder
Glance

**File**:\
`/etc/neutron/neutron.conf`
`/etc/cinder/cinder.conf`
`/etc/glance/glance-api.conf`
`/etc/glance/glance-registry.conf`

**Parameters**:

```bash
memcached_servers=10.104.71.11:11211,10.104.71.12:11211
```

### HA-Controller 구성 | Rabbitmq-server HA 구성

Rabbitmq 서비스를 중지하고 첫번째 노드에서 쿠키를 다른 노드에 복사합니다.

```bash
~# scp /var/lib/rabbitmq/.erlang.cookie root@control2:/var/lib/rabbitmq/.erlang.cookie
```

복사한 각각의 노드에서 erlang.cookie 파일의 권한을 맞춰줍니다.

```bash
 ~# chown rabbitmq:rabbitmq /var/lib/rabbitmq/.erlang.cookie 
 ~# chmod 400 /var/lib/rabbitmq/.erlang.cookie
```

모든 노드에서 rabbitmq-server 서비스를 시작/활성화합니다.

```bash
~# systemctl enable rabbitmq-server.servic
~# systemctl start rabbitmq-server.service
```

첫 번째 노드를 제외한 다른 노드에서 첫번째 노드로 클러스터 가입

```bash
 ~# rabbitmqctl stop_app 
  Stopping node rabbit@NODE... ...done.
  
  ~# rabbitmqtl join_cluster -ram rabbit@control1
  ~# rabbitmqctl start_app
  Starting node rabbit@NODE ... ...done
```

클러스터 상태 확인

```bash
[root@control1 ~]# rabbitmqctl cluster_status
Cluster status of node rabbit@control1
[{nodes,[{disc,[rabbit@control1,rabbit@control2]}]}, 
{running_nodes,[rabbit@control2,rabbit@control1]}, 
{cluster_name,<<"rabbit@control2">>},
{partitions,[]}, 
{alarms,[{rabbit@control2,[]},{rabbit@control1,[]}]}]
```

큐 대기열을 미러링하여 HA 구성하기 위해 정책을 만들어줍니다.

```bash
~# rabbitmqctl set_policy ha-all '^(?!amq\\.).*' '{"ha-mode": "all"}' 
```

### HA-Controller 구성 | Rabbitmq Durable Queue

세션이 연결된 기존 rabbitmq가 끝나는 경우 미러된 큐로 Failover 하기 위해
아래 옵션을 적용합니다
>**(주의) 이 부분을 사용하려면 모든 서비스에 이 옵션을 설정해야 합니다**

```bash
# All of Openstack Service Conf
[oslo_messaging_rabbit]
amqp_durable_queues = true 
```

해당 옵션 적용하기 전에 반드시 기존 큐를 모두 제거해주어야 합니다. 적용 전에 생성된 큐가 하나라도 있으면 에러가 발생합니다

```bash
~# rabbitmqctl stop_app  
~# rabbitmqctl reset     `기존 생성한 클러스터링 설정도 없어집니다`
```

### HA-Controller 구성 | pcs/corosync/pacemaker 설치 구성

```bash
# (공통) Control1, Control2

yum install -y pcs fence-agents-all

passwd hacluster     # pcs 데몬에서 사용할 hacluster 계정 패스워드 설정

systemctl start pcsd.service

systemctl enable pcsd.service

pcs cluster auth control1 control2

systemctl enable pacemaker corosync

systemctl start pacemaker corosync

# Control1 (Master)

pcs cluster setup --start --name openstack control1 control2

pcs status          # 클러스터 상태 확인

pcs cluster start --all

pcs cluster start

pcs property set stonith-enabled=false; crm_verify -L -V

# Control2 (Slave)

pcs property set stonith-enabled=false; crm_verify -L -V
```

- 오류! 하이퍼링크 참조가 잘못되었습니다.

**Username : hacluster**
![image6](media/image6.png)

![image7](media/image7.png)

![image8](media/image8.png)

### HA-Controller 구성 | Mariadb Galera Cluster

Mariadb 를 클러스터링하여 다중화 구성하기 위해 `galera cluster`를 사용합니다.
Qurum 방식으로 노드를 늘려나가기 때문에 홀수로 구성합니다

**!!! 주의 : 클러스터링된 노드들 중에서 하나의 노드로만 IO를 수행해야합니다
따라서, haproxy 로 active-backup-backup 구성이 반강제 됩니다.**

### HA-Controller 구성 | Mariadb Galera Configuration

Packstack 으로 설치할 경우 `/etc/my.cnf.d/server.cnf` 에 `wsrep` 옵션이 활성화 되어있으므로 이 부분을 주석 처리하고 `galera.cnf` 를 수정합니다.

```bash
# /etc/my.cnf.d/server.cn

#wsrep_cluster_name = galera_cluster
#wsrep_provider = none
#wsrep_sst_auth = root:
#wsrep_sst_method = rsync

# /etc/my.cnf.d/galera.cnf

[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0
wsrep_on=ON
wsrep_provider=/usr/lib64/galera/libgalera_smm.so
wsrep_cluster_name="svdi-galeracluster"
wsrep_cluster_address="gcomm://10.104.71.11,10.104.71.12,10.104.71.13"
wsrep_node_name=svdi-controller1
wsrep_node_address=10.104.71.11
wsrep_slave_threads=1
wsrep_certify_nonPK=1
wsrep_max_ws_rows=131072
wsrep_max_ws_size=1073741824
wsrep_debug=0
wsrep_convert_LOCK_to_trx=0
wsrep_retry_autocommit=10
wsrep_auto_increment_control=1
wsrep_drupal_282555_workaround=0
wsrep_causal_reads=0
wsrep_notify_cmd=
wsrep_sst_method=rsync
wsrep_sst_auth=root:sms980502!
innodb_buffer_pool_size=8G
innodb_buffer_pool_instances=4
```

3대의 mariadb를 설정한 뒤에 1대에서 먼저 아래의 명령을 실행합니다.

```bash
~# galera_new_cluster
```

나머지 2대에서는 아래와 같이 서비스를 실행합니다.

```bash
~# systemctl start mariadb
```

### HA-Controller 구성 | Mariadb Galera Cluster 상태 점검

아래의 명령으로 Galera Cluster에 노드가 묶인 것을 확인할 수 있습니다.

```bash
[root@svdi-controller1 my.cnf.d]# mysql -uroot -e "show status like  'wsrep_cluster_size';"
```

Variable_name | Value
:--:|:--:
wsrep_cluster_size |3

### HA-Controller 구성 | MariaDB Galera Cluster Recovery

클러스터링된 장비 3대가 한번에 재부팅 될 경우 자동으로 복구 되지 않는다.
`/var/lib/mysql/grastate.dat` 에서 `seqno` 로 마지막에 살아있는 노드를 순차적으로 서비스를 기동할수도 있지만 간편한 방법은 클러스터링을 다시 맺어주는 방법입니다.

```bash
 ~# systemctl stop mariadb  -> 오래 걸리는 경우 mysql 프로세스를 찾아서 kill
 ~# rm -f /var/lib/mysql/grastate.dat 
 ~# rm -f /var/lib/mysql/galera.cache
 ~# galera_new_cluster  
```

### HA-Controller 구성 | Openstack API HA Proxy

```bash
~# yum install -y keepalived haproxy
```

컨트롤러 HA 구성하고 Openstack API에 대해서 HAPROXY 처리를 하지 않는 경우 VIP를 핸들링하는 컨트롤러에서 특정 서비스가 멈추는 경우 해당 서비스를 사용할 수 없습니다
VD-i 운영과 무관한 서비스를 제외한 아래의 서비스만 haproxy에 등록하여 운영합니다

Service | Port
----|----
Kestone | 5000
Nova | 8774, 8778
Neutron | 9696
Cinder | 8776
Rabbitmq | 5672
MariaDB | 3306

MariaDB가 설치되지 않은 Network 노드 2대에 keepalived, haproxy 를 설치하여 운영합니다.
(MariaDB가 3306을 사용하고 있을 때는 haproxy에서 3306을 열수 없습니다.  둘 중에 하나의 포트를 바꿀 수 있지만 관련 후속조치가 필요해집니다

### HA-Controller 구성 | Openstack API HAProxy Keepalived Configuration

```bash
# MASTER

# /etc/keepalived/keepalived.conf

global_defs {

    notification_email {

}

smtp_server 127.0.0.1     # You can specifiy your own smtp server here

    smtp_connect_timeout 15

}

# Define the script used to check if haproxy is still working

# 3306 포트에 대한 헬스체크를 수행하는 스크립트인데 뭔가 부실하다..개선하자
# haproxy 프로세스를 다 중단되면 LBaasV2 가 같이 중단 될수도 있습니다

vrrp_script chk_haproxy {
    #script "killall -0 haproxy"
    script "nc -z 127.0.0.1 3306"
    interval 2
    weight 2
}

# Configuation for the virtual interface
vrrp_instance VI_1 {
  
    interface bond0
    state MASTER
    priority 101
    virtual_router_id 51

    smtp_alert          # Activate email notifications

    authentication {
        auth_type PASS
        auth_pass myPassw0rd      # Set this to some secret phrase
    }

    # The virtual ip address shared between the two loadbalancers
    virtual_ipaddress {
        10.104.102.23
    }

    # Use the script above to check if we should fail over 
    track_script {
        chk_haproxy
    }

}
```

```bash
# SLAVE
# /etc/keepalived/keepalived.conf

global_defs {
    notification_email {
}

smtp_server 127.0.0.1     # You can specifiy your own smtp server here
    smtp_connect_timeout 15
}

# Define the script used to check if haproxy is still working
vrrp_script chk_haproxy {
    #script "killall -0 haproxy"
    script "nc -z 127.0.0.1 3306"
    interval 2
    weight 2
}

# Configuation for the virtual interface
vrrp_instance VI_1 {

    interface bond0
    state BACKUP
    priority 102
    virtual_router_id 51

    smtp_alert          # Activate email notifications

    authentication {
        auth_type PASS
        auth_pass myPassw0rd      # Set this to some secret phrase
    }
    
    # The virtual ip address shared between the two loadbalancers
    virtual_ipaddress {
        10.104.102.23
    }

    # Use the script above to check if we should fail over
    track_script {
        chk_haproxy
    }
}
```

### HA-Controller 구성 | Openstack API HAProxy Configuration

```bash
global
       log 127.0.0.1   local2
       maxconn 65535
       user root
       group root
       daemon
       stats socket /var/run/haproxy.sock mode 600 level admin

defaults
    log global
    option redispatch
    retries 3
    timeout http-request 10s
    timeout http-keep-alive 10s
    timeout queue 1m
    timeout connect 10s
    timeout client 1m
    timeout server 1m
    timeout check 10s
    balance roundrobin

frontend mysql_cluster_frontend
    bind *:3306
    mode tcp
    option clitcpka
    timeout client 3600s
    option tcplog
    default_backend galera_cluster_backend

backend galera_cluster_backend
    mode tcp
    option tcpka
    timeout server 3600s
    balance roundrobin
    server control1 10.104.102.14:3306 check backup
    server control2 10.104.102.15:3306 check weight 1
   server network1 10.104.102.13:3306 check backup

listen stats 0.0.0.0:9000
        mode http
        log global
        stats enable
        stats refresh 5s
        stats uri /stats
        stats realm HAProxy\ Statistics
        stats auth admin:myPassword
        stats admin if TRUE

frontend keystone_front
    mode http
    http-request del-header X-Forwarded-Proto
    option httplog
    option forwardfor
    http-request set-header X-Forwarded-Proto https if { ssl_fc }
    bind *:5000
    default_backend keystone_back

backend keystone_back
    mode http
    balance roundrobin
    server control1 10.104.102.14:5000 check inter 2000 rise 2 fall 5
    server control2 10.104.102.15:5000 check inter 2000 rise 2 fall 5

frontend neutron_front
    mode http
    http-request del-header X-Forwarded-Proto
    option httplog
    option forwardfor
    maxconn 10000
    http-request set-header X-Forwarded-Proto https if { ssl_fc }
    bind *:9696
    default_backend neutron_back

backend neutron_back
    balance roundrobin
    mode http
    fullconn 5000
    server control1 10.104.102.14:9696 check inter 2000 rise 2 fall 5
    server control2 10.104.102.15:9696 check inter 2000 rise 2 fall 5

frontend cinder_front
    mode http
    http-request del-header X-Forwarded-Proto
    option httplog
    option forwardfor
    http-request set-header X-Forwarded-Proto https if { ssl_fc }
    bind *:8776
    default_backend cinder_back

backend cinder_back
    mode http
    server control1 10.104.102.14:8776 check inter 2000 rise 2 fall 5
    server control2 10.104.102.15:8776 check inter 2000 rise 2 fall 5

frontend nova_front
    mode http
    http-request del-header X-Forwarded-Proto
    option httplog
    option forwardfor
    http-request set-header X-Forwarded-Proto https if { ssl_fc }
    bind *:8774
    default_backend nova_back

backend nova_back
    mode http
    balance roundrobin
    server control1 10.104.102.14:8774 check inter 2000 rise 2 fall 5
    server control2 10.104.102.15:8774 check inter 2000 rise 2 fall 5

frontend nova_placement_front
    mode http
    http-request del-header X-Forwarded-Proto
    option httplog
    option forwardfor
    http-request set-header X-Forwarded-Proto https if { ssl_fc }
    bind *:8778
    default_backend nova_placement_back

backend nova_placement_back
    mode http
    balance roundrobin
    server control1 10.104.102.14:8778 check inter 2000 rise 2 fall 5
    server control2 10.104.102.15:8778 check inter 2000 rise 2 fall 5
```

### HA - Network 구성

네트워크 노드의 HA 는 Openstack Neutron의 Failover 기능을 사용합니다.

### HA - Network 구성 | Configuring Layer 3 high availability(HA)

Controller

```bash
# /etc/neutron/neutron.conf

[DEFAULT]
l3_ha = True
max_l3_agents_per_router = 3
min_l3_agents_per_router = 3

# /etc/openstack-dashboard/local_settings
# line:373

OPENSTACK_NEUTRON_NETWORK = {
    'enable_distributed_router': False,
    'enable_firewall': False,
    **'enable_ha_router': True,**
    'enable_lb': True,
    'enable_quotas': True,
    'enable_security_group': True,
    'enable_vpn': False,
    'profile_support': None,
}
```

### HA - Network 구성 | L3 HA 구성 검증

네트워크 노드에서 아래의 명령어로 활성화되어서 IP를 들고있는 물리적 노드를 찾습니다.

```bash
~# ip netns
~# ip netns exec qrouter-dbecd93b-45c1-4445-a19f-86fd7bafe0b8 ip a
```

활성화되어있는 qrouter 에서 ha 포트의 링크를 다운 시키면 자동으로 다른 물리적 노드의 qrouter 가 IP를 가져오며 활성화됩니다  
Failover 될 때 네트워크 단절 없이 ping 1개 정도 유실되는 수준이므로 영향은 미미합니다

```bash
~# ip netns exec qrouter-dbecd93b-45c1-4445-a19f-86fd7bafe0b8 ip link set ha-b32b8df3-9b down
```

### HA - Network 구성 | High-availability for DHCP

Controller

```bash
#/etc/neutron/neutron.conf

[DEFAULT]
dhcp_agents_per_network = 3
```

### HA - Network 구성 | High-availability for LBaasV2

Controller / Network

```bash
# /etc/neutron/neutron_lbaas.conf

[DEFAULT]
allow_automatic_lbaas_agent_failover=True
```

### HA - Network 구성 | Nova-Compute Evacute

TBD

## Openstack(Stein) Tuning for VD-i

### 성능 최적화 참고자료

아래의 표는 인텔에서 작성한 “Performance Optimization Study: China Railway’s Ultra-large Scale OpenStack\* Industry Cloud Based on Intel® Architecture” 의 파라메터 조정 수치이며 VD-i에서 실제 적용된 항목은 마스킹(노란색) 되어 있습니다.

![image_2022-08-24_135531](media/image_2022-08-24_135531.png)
![image_2022-08-24_135620](media/image_2022-08-24_135620.png)

### Openstack에 실제 적용한 튜닝 옵션

![image_2022-08-24_140325](media/image_2022-08-24_140325.png)

### 기타 튜닝 - BIOS, OS, RAID 등

![image_2022-08-24_141410](media/image_2022-08-24_141410.png)

## Troubole Shooting(Stein)

### 호스트 서버가 모두 종료되는 경우

1) 모든 서버 재기동

2) MariaDB를 갖고 있는 서버에서 아래의 절차를 진행합니다.

```bash
(example)
Controller#1 - MariaDB#1
Controller#2 - MariaDB#2
Network#1 - MariaDB#3

# MariaDB#1
systemctl stop mariadb
rm -f /var/lib/mysql/galera.cache
rm -f /var/lib/mysql/grastate.dat
galera_new_cluster

# MariaDB#2 , MariaDB#3
systemctl stop mariadb
rm -f /var/lib/mysql/galera.cache
rm -f /var/lib/mysql/grastate.dat
systemctl start mariadb
```

3) Controller #1, #2 에서 아래의 명령어로 오픈스택 서비스를 재기동합니다.

```bash
~# source /root/keystonerc_admin
~# openstack-service restart
```

4) 아래 명령어로 Openstack 서비스를 점검합니다.

```bash
~# openstack compute service list
~# openstack volume service list
~# openstack network agent list
```

5) VD-i MGMT 환경을 재기동합니다.

- MariaDB 인스턴스 3개를 먼저 기동하여 위의 MariaDB 복구 절차에 따라 복구 진행
- Broker #1, #2 및 VSMetric 인스턴스 재기동
- Broker 인스턴스에 접속하여 아래와 같이 포트 오픈 여부를 확인합니다.

```bash
root@vd-i-broker2:/somansa/vdi/vsmgmt# netstat -ntlp

Proto Recv-Q Send-Q Local Address Foreign Address State    PID/Program name
tcp        0      0 0.0.0.0:9000   0.0.0.0:*     LISTEN    1428/haproxy
tcp        0      0 0.0.0.0:3306   0.0.0.0:*     LISTEN    1428/haproxy
tcp        0      0 127.0.0.1:7789 0.0.0.0:*     LISTEN    1384/nginx: master
tcp        0      0 0.0.0.0:80     0.0.0.0:*     LISTEN    1384/nginx: master
tcp        0      0 127.0.0.1:7443 0.0.0.0:*     LISTEN    1384/nginx: master
tcp        0      0 0.0.0.0:22     0.0.0.0:*     LISTEN    1371/sshd
tcp        0      0 127.0.0.1:9080 0.0.0.0:*     LISTEN    1384/nginx: master
tcp        0      0 0.0.0.0:90     0.0.0.0:*     LISTEN    1384/nginx: master
tcp        0      0 0.0.0.0:443    0.0.0.0:*     LISTEN    1384/nginx: master
tcp        0      0 0.0.0.0:9789   0.0.0.0:*     LISTEN    1305/bin/socks5-bro
tcp        0      0 0.0.0.0:61790  0.0.0.0:*     LISTEN    24006/node
tcp6       0      0 :::22          :::*          LISTEN    1371/sshd
tcp6       0      0 :::8000        :::*          LISTEN    24006/node
```

오픈하지 않은 포트에 대해 해당 서비스를 기동합니다.

```bash
nginx : 80, 443, 7443, 90, 7789, 9080
mbroker : 9789
vsmgmt : 8000
```

### Openstack Service

/var/log 하위의 Openstack 서비스에서 공통적으로 발생하는 로그에 대한 조치

증 상 | 원 인 | 조 치
---|---|---
connection pool is full | 대규모 클러스터 환경에서 발생하는 이슈로 python에서 한번에 처리하는 pool을 초과하는 경우 발생| \#/usr/lib/python2.7/site-packages/requests/adapters.py DEFAULT_POOLSIZE = 1000
AMQP server is unreachable  | Openstack서비스와  Rabbitmq 간의 통신 에러 |통신구간 확인 및  rabbimq-server 서비스 점검

### Openstack Service | Database DBConnectionError

에러로그:

```bash
RemoteError: Remote error: DBConnectionError (pymysql.err.OperationalError)
(2003, "Can't connect to MySQL server on '[DATABASE_IP]' ([Errno 111] ECONNREFUSED)")
```

조치:
DATABASE_IP에 대한 네트워크 연결을 점검합니다. 연결에 이상이 없으면 MariaDB의 커넥션 파라메터를 점검합니다

### Openstack Service | Database DBError

에러로그:

```bash
Remote error: DBError (pymysql.err.InternalError) (1129, u"Host '10.104.71.14' is blocked because of many connection errors; unblock with 'mysqladmin flush-hosts'")
```

조치:
DB 커넥션 비정상 종료로 인해 IP가 차단된 것으로 MariaDB에 접속하여 `mysqladmin flush-hosts` 명령어로 임시조치 이후 DB와 서비스 통신구간의 timeout 설정이 충분한지 확인합니다.

### Network Fail

### Network Fail | Neutron LBaaSV2

LBaasSV2 서비스는 리눅스 네임스페이스에서 생성한 인터페이스를 사용하며 삼중화 구성되어 있습니다. 그리고 삼중화 네트워크 노드중 1대에서만 구동해야 하며 만약 중복실행하는 경우 같은 네트워크내에 동일 IP가 중복되어 라우팅 오류가 발생합니다

Openstack Dashboard > 프로젝트 > 네트워크 > Neutron LoadBalancer 에서 로드밸런서의 UUID 를 확인한 다음 네트워크 서버에서 `ip netns` 명령어로 아래와 같이 세개의 노드 중에 하나만 있는지 확인합니다. UUID가 다르면 문제없습니다.

```bash
[root@svdi-network1 ~]# ip netns
qdhcp-41b925ea-260c-4244-b160-576246f13c7a (id: 2)
qlbaas-cded1ade-6e88-495a-9e64-d7b807775384 (id: 13)  /중요/
qrouter-623a85da-674f-4ed7-8cf1-610871b3c181 (id: 9)

[root@svdi-network2 ~]# ip netns
qdhcp-a4ea948a-534d-4192-b55d-4480b545f393 (id: 4)
qrouter-623a85da-674f-4ed7-8cf1-610871b3c181 (id: 9)

[root@svdi-network3 ~]# ip netns
qdhcp-0dfc3d78-3c03-4d58-aba8-cad71c64b84e (id: 12)
qrouter-623a85da-674f-4ed7-8cf1-610871b3c181 (id: 9)  
```

### Network Fail | Proxy-ARP

Openstack 환경에 NAT를 사용하지 않고 VD에 실제 IP를 할당하기 위해서는 Proxy-arp 를 qrouter에 적용해야 합니다. 문제발생시 Openstack 내부와 외부망이 통신이 불가능해집니다.  
호스트서버에서 아래의 스크립트를 실행하면 서버 내 모든 qrouter에 proxy-arp 를 활성화 합니다

Network #1, #2, #3

```bash
 ~# sh /root/set_proxy_arp.sh
```

### VD Instance Fail

Nova 인스턴스 장애 상황에 대한 조치  
Openstack 대시보드에서 `Status` 가 Error 로 표시된 인스턴스의 이름을 클릭하면, 해당 인스턴스 상태변경에 대한 에러내용을 확인할 수 있습니다.

### VD Instance Fail | Instance Status - Error

1) Openstack Project에 할당된 Quata(인스턴스/볼륨/네트워크포트)가 초과되었는지 확인합니다.
2) Block Device Allocation Failed : 볼륨 생성 시간이 MessagingQueue Timeout 보다 오래 걸려 발생하므로 볼륨 생성에 이상이 없는지, /etc/nova/nova.conf의 rpc_response_timeout 값이 600 이상인지 확인합니다. 스냅샷 기반으로 생성한 경우 이런 장애는 거의 발생하지 않습니다.

>**Error 상태인 VD(인스턴스)의 데이터를 반드시 복구해야 하는 경우**  
>(복구조건 - 볼륨이 살아있고 깨지거나 하는 손상이 없어야 합니다)
>
>1. 인스턴스를 제거할 경우 볼륨이 같이 사라질 수 있으므로 해당 볼륨의 스냅샷을 생성합니다
>2. 사용자 VD를 새로 생성하거나 재생성합니다
>3. 스냅샷에서 볼륨을 생성한 다음 볼륨>연결관리 기능으로 볼륨을 새로 생성한 VD에 연결합니다
>4. 재생성한 VD에서 추가드라이브로 복구한 볼륨을 확인할 수 있습니다.

### VD Instance Fail | VirtualInterfaceCreateException

에러로그:

```bash
VirtualInterfaceCreateException
```

조치:

1) 인스턴스에 할당할 가상인터페이스 생성 실패로 Controller 노드의 neutron-server 서비스 상태 또는 통신 상태를 점검합니다
2) 할당할 Private Network 에서 포트 Quata 가 초과 되었는지 임의로 포트생성이 가능한지 확인합니다
