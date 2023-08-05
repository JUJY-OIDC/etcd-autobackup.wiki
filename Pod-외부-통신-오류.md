# 문제 상황
자체 구축한 k8s cluster 에 pod 를 배포하면, 외부와 통신이 안되는 오류 발생!

## 해결 1) hostNetwork 지정
```yaml 
apiVersion: batch/v1
kind: Job
metadata:
  name: oci-etcd-backup-job
spec:
  ttlSecondsAfterFinished: 600
  template:
    spec:
      hostNetwork: true
      # dnsPolicy: Default -> 없어도 됨

```

### hostNetwork & dnsPolicy 란?
파드별로 dns 정책을 설정하는 필드로 default 값은 `ClusterFirst` 이다.
`hostNetwork` 가 true 로 설정될 경우 dnsPolicy 를 default 값인 `ClusterFirst` 로 설정할 경우 dnsPolicy 는 `Default` 정책으로 동작한다. 
(dnsPolicy 만 Default 로 설정할 경우 통신 안됨)

→ 결국 hostNetwork 은 true , dnsPolicy 는 Default 로 설정되어야 한다.

**🧀 왜 통신이 되었을까?**

생성된 pod 의 IP 를 보면 master node (배포된 노드) 의 IP 와 동일한 값을 IP 로 가진다. 

(전)

![image](https://github.com/JUJY-OIDC/etcd-autobackup/assets/57140735/81309009-c907-4874-baff-40876dd9a30b)

(후)

![image](https://github.com/JUJY-OIDC/etcd-autobackup/assets/57140735/ab75fa75-838e-4d2c-93c1-c330eeb5e79c)

→ 현재 master node 에 worker node taint 를 해지해서 같이 사용중이다. master node 의 ip 가 고정 ip 라 dns 통신이 되는 것으로 예상된다.

**🧐 보안적으로 알맞은 방법일까?**

pod 는 ReplicaSet 과 같은 controller 에서 자유롭게 생겼다가 없어질 수 있다. 따라서 고정 ip 가 아닌 임시 ip 를 가지고 있다. 

이런 pod 가 dns 통신을 하기 위해서는 고정 ip 가 필요하고, 유동적으로 변화하는 pod 에 고정 ip 를 줄 수 없으므로 service 를 사용해서 앞 단에 ip 를 부여해주는 방법을 사용하는것이 권장된다.

> 💡 쿠버네티스 공식 페이지의 `Service` 정의: `Service`는 `Pod`를 네트워크 서비스로 어플리케이션을 노출 시키기 위한 추상화된 방법을 제공합니다. 쿠버네티스에서는 서비스 탐색(역자주: 서비스의 끝점을 알아내기 위한 방법)을 위해 특별한 방법을 사용하지 않아도 됩니다. 단지 서비스의 이름만 알고 있으면 됩니다. 쿠버네티스는 각 `Pod`마다 고유의 IP주소를 제공하고 그곳들을 묶어서 단일한 DNS 이름을 부여하여 부하를 분산 시킵니다.


** -> 보안적으로 `hostNetwork` 을 지정하는 것은 옳지 않고, Service 를 사용하는 것이 권장된다.**

## 해결 2) Service 지정
결론 : Service 생성하고 통신을 시도했지만 여전히 통신이 되지 않았다.

## 최종 해결 방안
NCP 로 이전하여 테스트했고
통신이 원활하게 잘되는 것을 확인하고, **최종적으로 OCI 환경에서 NCP로 이전하였습니다**.
