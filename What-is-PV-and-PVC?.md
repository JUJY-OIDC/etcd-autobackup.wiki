# Intro

PersistentVolume Subsystem은 사용자 및 관리자에게 스토리지 사용 방법에서부터 **스토리지가 제공되는 방법에 대한 세부 사항을 추상화하는 API**를 제공하는데, 이 두 API는 아래와 같다.

1️⃣ PersistentVolumes<br>
2️⃣ PersistentVolumeClaims

![image](https://user-images.githubusercontent.com/72396865/255209390-1c0eaab9-6a39-4404-b414-ba3eb527cda5.png)
<br>

# Main

### 0️⃣ Volume

공식문서에서 PV와 PVC 개념을 본격적으로 들어가기 전에 volume에 대한 이해가 필요하다고 얘기해서 volume부터 정리해봤음〰️<br>

초기 docker의 컨테이너에서는 데이터 저장 공간으로 volume을 사용했다. pod에서 직접 volume을 지정하면 원하는 스토리지를 쉽게 설정할 수 있다.

![image](https://user-images.githubusercontent.com/72396865/255209386-d3b313ed-3832-4b30-8564-fc3ba7456714.png)

이렇게 volume을 지정하면, volume이 변경될 때마다 해당 volume을 사용하는 pod의 설정을 변경해 재배포하는 상황이 발생하면 yaml 파일을 수정해야 하는 번거로움이 발생하게 된다. 이 문제를 해결하기 위해 persistent volume을 사용하게 된다. <br><br>

### 1️⃣ PersistentVolumes

> 볼륨 자체를 뜻하는 것으로, 클러스터와 연결된 물리 저장소의 추상화이다.

추상화된 가상의 volume 객체를 생성해 세부적인 스펙은 persistent volume을 연결하는 방식으로 구현된다. 즉, **pod는 PVC만 연결**해 실제 volume이 변경되면 PVC에서 persistent volume(local)만 다른 것으로 교체 가능해 편리하다.

![image](https://user-images.githubusercontent.com/72396865/255209382-7f307913-6266-4923-b1e3-4bd4b3f3ce48.png)

- 특징
    - 스토리지 클래스를 사용해 동적으로 프로비저닝할 수 있거나 클러스터 관리자가 명시적으로 생성할 수 있는 클러스터 리소스
    - 노드가 클러스터 리소스인 것처럼, PV는 클러스터 리소스이다. 즉, 클러스터 안에서 자원으로 다룬다.
    - PV는 Volumes과 같은 볼륨 플러그인이지만, PV를 사용하는 개별 파드와는 별개의 라이프사이클을 가진다.
        - 클러스터가 변경되고 pod가 삭제 및 재성성됨에 따라 PV로 표시되는 데이터가 계속 존재❓
    - 전체 클러스터에 사용할 수 있어 모든 namespace에 액세스 가능<br><br>

💡 여기서, **스토리지 클래스**란 무엇일까⁉️<br>
관리자가 제공하는 스토리지의 `classes`를 설명할 수 있는 방법을 제공하는 것으로, pod가 새 스토리지를 동적으로 요청하기 위해 PVC를 요구할 때  **PV의 동적 프로비저닝**을 허용한다. 즉, kubernetes에 물리적 스토리지에 대한 액세스 권한을 부여하는 것이다.
<br>
각 스토리지 클래스에는 해당 스토리지 클래스에 속하는 PersistenceVolume을 동적으로 프로비저닝할 때 사용되는 `provisioner`, `parameters`, `reclaimPolicy` 필드가 포함된다.
<br><br>
> ✔️ 스토리지 클래스를 정의하는 이유<br>
> pod가 몇 개 생성될지 알 수 없기 때문에 이를 예상해 항상 큰 사이즈의 volume을 일단 생성해 pod가 요청할 때마다 이를 할당하도록 함<br>
> 👉🏻 즉, 스토리지 클래스에 사양만 정의하고, 여기에 맞는 PV를 나중에 할당할 수 있도록 하는 것임 

예시 | storage-class.yaml

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp2
reclaimPolicy: Retain # pv를 사용하지 않아도 회수하지 않는 옵션 retain
allowVolumeExpansion: true
mountOptions:
  - debug
volumeBindingMode: Immediate
```
<br>
⚠️ 주의할 점

- 스토리지 클래스 오브젝트 이름이 pod에서 사용되기 때문에 매우 중요
- 관리자는 스토리지 클래스 오브젝트를 처음 생성할 때 클래스 이름과 기타 파라미터를 설정
- 일단 생성된 오브젝트는 업데이트 불가능
<br>

> **Job과 Pod**
> - job이 pod를 만들고 파드를 실행해 job이 정상적으로 수행되면 pod를 종료시켜줌
> - job이 정상적으로 수행되지 않으면 job은 새로운 pod를 실행하게 된다.

<br>

### 2️⃣ PersistentVolumeClaims

> 사용자가 PV에 하는 요청<br>
![image](https://user-images.githubusercontent.com/72396865/255209362-59b88c16-a3f5-4e91-970b-2e0968ad9377.png)
<br>

# Reference
- [persistent volumes](https://kubernetes.io/ko/docs/concepts/storage/persistent-volumes/)
- [persistent volumes, persistent volumes claims](https://medium.com/devops-mojo/kubernetes-storage-options-overview-persistent-volumes-pv-claims-pvc-and-storageclass-sc-k8s-storage-df71ca0fccc3)
- [persistent volumes, storage class](https://m.blog.naver.com/freepsw/222005161870)
- [storage class](https://kubernetes.io/ko/docs/concepts/storage/storage-classes/)

