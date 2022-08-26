# Openstack Configuration

## Project 생성
- 사용할 Project(=Tenant) 를 생성합니다.

![](media/image14.png)

- 프로젝트 멤버를 할당합니다
admin의 경우 관리자 항목도 같이 볼 수 있도록 admin 권한을 추가합니다
![](media/image15.png)

-  “Qutas 수정” 항목에서 프로젝트에 필요한 리소스를 할당합니다
![](media/image16.png)
![](media/image17.png)

![](media/image18.png)


## Network 설정

### Public 네트워크 설정
![](media/[image19.png)

- 오픈스택에서 가장 상위에 위치하는 레이어인 Public 네트워크를 먼저 구성합니다
- 관리 > 네트워크 항목에서 네트워크를 생성합니다

![](media/image20.png)

- 프로젝트는 admin이든 service든 “공유” 옵션을 켜기 때문에 상관없다.
- Provider Network 는 설치할 때 지정한 Flat 을 선택해야합니다.
- 물리적인 네트워크는 extnet이며 이 값은 아래 파일에서 확인할 수 있다.
```
# answer.txt
CONFIG_NEUTRON_OVS_EXTERNAL_PHYSNET=extnet
```

```
# Network Node
#/etc/neutron/plugins/ml2/openvswitch_agent.ini

[ovs]
bridge_mappings=extnet:br-ex,physnet10:br-port,physnet1:br-pv
```

-  다른 테넌트(프로젝트)도 사용해야 하므로 공유를 켜주고 외부네트워크이기 때문에 외부네트워크 항목도 체크해준다.
![](media/image21.png)

-  Public Network 가 사용할 서브넷을 지정해준다.
![](media/image22.png)

-  Public Network에 사용할 Pool과 DNS를 지정할 수 있다

![](media/image23.png)


### Private 네트워크 설정
- ==Private 네트워크는 환경에 따라 VD 인스턴스에 실제 IP를 할당하느냐 완전한 사설 네트워크를 만드느냐에 따라서 SNAT 활성화/비활성화 여부를 선택합니다==
- ==100개 VD인스턴스를 오픈스택 외부에서 IP를 100개로 보느냐 Router IP 한 개로 보느냐 차이다.

#### SNAT 활성화

##### 라우터 생성
- 아래와 같이 SNAT를 활성화 시킨 뒤 라우터를 생성합니다(고가용성 모드인 HA모드는 optional)

![](media/image24.png)
 
- 네트워크의 서브넷을 생성해준다. SNAT를 사용하므로 서브넷 클래스에 대한 제약없이(A클래스도 가능) 필요한 만큼 생성합니다

![](media/image27.png)


##### Private 네트워크 생성 - SNAT Enabled
- Tenant 네트워크를 생성합니다. 다른 Tenant에서도 사용할 네트워크라면 공유를 켜준다.

![](media/image25.png)


- 네트워크 서브넷을 생성합니다. SNAT를 사용하지 않으므로 실제 네트워크 환경에 맞도록 서브넷을 구성합니다.

![](media/image27.png)


##### L3 라우팅 - SNAT Disabled

![](media/image30.png)
 
- Public 대역의 router 포트를 위의 그림과 같이 구성된 경우, 하단 네트워크 포트가 별도 서브넷을 구성한 경우 상단의 ARP는 Router에 포함된 서브넷이 아니기 때문에 ARP가 하단으로 넘어오지 않으며 하단의 서브넷에서 올라오는 ARP들도 상단으로 넘어가지 않게 됩니다
- 따라서 Router에서 밑에서 위로 올라오는 ARP를 상단 게이트웨이로 넘겨주고, 상단의 10.104.105.0/24 서브넷에 대한 ARP를 하단으로 내려줄 수 있도록 설정을 추가합니다

-  상단 스위치
```
# DELL 스위치 기준
ip route 10.104.105.0/24 10.104.102.10
```

-  Router > 정적경로
![](media/image31.png)

-  (네트워크노드) Proxy ARP
   아래의 스크립트는 ip netns 로 검색되는 qrouter 에 대하여 모든 포트에 대해 proxy_arp 를 0에서 1로 바꿉니다.
   
```
#!/bin/bash

router_list=(`ip netns | grep qrouter | awk '{print $1}'`)

for router in ${router_list[@]}
do
    router_int=$(ip netns exec ${router} ls /sys/class/net/ | grep ^q)

    for interface in ${router_int[@]}
    do
        ip netns exec $router bash -c "echo 1 > proc/sys/net/ipv4/conf/${interface}/proxy_arp"
    done

done
```



## Computer Flavor 구성
-  관리 > Compute > Flavor 메뉴에서 사용할 Flavor 를 생성합니다
-  vCPU : 인스턴스에 제공할 가상화 코어 개수
-  RAM : 인스턴스에 제공할 메모리 량
-  Root 디스크 : 컴퓨트노드 안에 생성하여 사용할 디스크. 네트워크 기반 스토리지(ceph)을 사용하므로 0 으로 설정합니다.

-  Ephermeral Disk : 인스턴스에서 사용하는 임시디스크로 사용하지 않는다.

![](media/image32.png)


## Glance Image 업로드
-  Openstack 에서 사용할 인스턴스에 대한 초기이미지를 올린다.
-  기본적으로 qcow2 포멧으로 생성된 이미지를 사용합니다. (확장자: .img  .qcow2)

![](media/image33.png)


-  **(중요) 메타데이터를 포함하는 윈도우 이미지의 경우 아래 부팅 관련 메타데이터를 추가하지 않으면 부팅이 되지 않습니다
   
   **부팅부분 필수 설정**
```
   hw_disk_bus : scsi
   hw_scsi_model : virtio-scsi
```
   
   **성능부분 필수 설정**
```
   hw_cpu_sockets : 2
   os_type : windows   
```

 ![](media/image34.png)

## (Multi-Node) 호스트집합

- 관리 > Compute > 호스트집합 메뉴에서 Compute 노드들을 그룹핑하여 가용성 존을 나눌 수 있다. 
![](media/image35.png)

## 인스턴스 생성
   - 프로젝트 > Compute > 인스턴스 메뉴로 이동하여 “인스턴스 시작” 버튼으로 인스턴스를 생성합니다.
![](media/image36.png)



