## Rhel 8과 CentOS 8 OS에서 발생하는 Calico CNI 쿠버네티스 클러스터 네트워크 에러
<br>
Rhel 8이나 CentOS 8 운영체제에서 Calico CNI를 사용하여 쿠버네티스 클러스터를 구축하는 경우 다음과 같은 에러들이 발생할 수 있다. <br><br>

+ 파드에서 서비스로의 통신은 작동할 수 있어도, **파드와 파드간 통신에 문제**가 발생하는 경우
+ **kubelet이 정상적으로 작동하지 않아** 컨테이너 런타임을 실행하는데 문제가 발생할 수 있다
  - kubeadm이 정상적으로 설치되지 않는다

<br>

위와 같은 에러는 **kube-proxy가 iptables 1.8 버전 이상과 호환되지 않기 때문**에 발생하는 에러이다. <br>
쿠버네티스의 컨트롤 플레인 컴포넌트인 kube-proxy는 쿠버네티스 클러스터의 모든 네트워크 규칙 및 내/외부적인 통신 아키텍처를 담당한다. <br>
하지만 kube-proxy는 기본적으로 Linux의 네트워크 규칙 시스템인 iptables를 이용하여 네트워크를 제어하도록 설정되어 있는데, <br>
네트워크 설정을 **iptables 대신 "nftables"를 사용하도록 설정**하면 된다.

<br>

nftables 설정으로서, **"calico-node" DaemonSet에서 환경 변수 FELIX_IPTABLESBACKEND을 "NFT"로 설정**하면 Calico가 "iptables" 대신 "nftables"를 사용하게 된다.

<br>

### 솔루션
---

따라서 해결 과정은 다음과 같다.

1. **sudo vim /etc/modprobe.d/10-blacklist-iptables.conf** 파일을 생성하여 **blacklist ip_tables**를 입력하고 저장한다
2. **sudo dracut -f**
3. 노드 재부팅 (**sudo reboot**)
4. "calico-node" 데몬 셋에서 컨테이너 환경변수(env)를 추가한다(**$CALICO_INSTALL_PATH/calico.yaml**에서 **"calico-node"이름의 DaemonSet**을 찾아서 env 섹션에서 환경 변수 추가)
>   - name: FELIX_IPTABLESBACKEND
>   - value: NFT

<br>

### 참고
---
+ https://mihail-milev.medium.com/no-pod-to-pod-communication-on-centos-8-kubernetes-with-calico-56d694d2a6f4
