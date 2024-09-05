# 목표
1. 개발한 API에 대해 배포 시 얼마나 많은 요청을 안정적으로 받아내는지 확인하고, 최대한 많은 요청을 받아낼 수 있도록 끊임없이 개선한다.
2. 성능 향상을 위한 물리적 자원은 AWS 클라우드 서비스에서 제공하는 무료 혜택을 최대한 활용하여 해결한다.
3. 매번 성능 테스트를 실시한 결과를 기록하고, 성능이 향상되지 않았다면 그 이유에 대해 탐구하여 기록한다.

# 성능 테스트 툴 선정
ngrinder 사용

# 초기 성능 예산 선정
성능 테스트에 대해 아직 미숙하고, 실 배포 서비스가 아니기 때문에 트래픽을 명확히 설정할 수 없다는 문제가 있음.
그래서 가상의 지표를 토대로 예산을 산정하기로 결정

쇼핑몰 일일 주문량이 100만건이라고 가정.

상품의 주문까지 시나리오가 있지만(로그인, 상품 조회, 장바구니 등록 등) 오로지 주문-결제 API의 성능만을 테스트하기로 결정.

따라서 일당 100만건의 API 호출이 발생한다고 가정.

1일 평균 RPS = 1일 총 요청 수 / (24 * 60 * 60) = 1,000,000 / 86400 = 11.6 RPS

1일 최대 RPS = 1일 평균 rps * 3(예상치) = 34.8 RPS

주문-결제 API 목표 소요시간 = 최대 3초

vUSER = 목표 RPS * API 목표 소요시간 / 단일 테스트당 요청 수 = 34.8 * 3 / 1 = 104.4

따라서 일일 100만건의 주문 API 호출을 감당하려면 vUSER을 반올림하여 105로 설정하여 테스트 실시

# 성능 테스트 과정

## 현재 작성된 주문-결제 로직

전체적인 비즈니스 로직의 흐름에 대한 대략적인 코드는 아래와 같다.
```
public void order(Request request) {
  // 트랜잭션 1
  createOrder(request) // request를 토대로 주문, 주문-상품 엔티티 생성
  reduceStock(request.getQuantity()) // quantity만큼 재고 차감. 차감 불가 시 에러 발생(비관적 락)
  PaymentResponse paymentResponse = paymentApproveRequest(request.getPaymentInfo()) // 토스페이먼츠 결제 승인 API 호출. 완료까지 평균 1.5초 소요(mock)
  createPayment(paymentResponse) // 결제 승인 결과를 토대로 결제 엔티티 생성
}
```

### 성능 테스트 결과

- 테스트 스펙

WAS : t2.micro 인스턴스 1대

DB : t3.micro RDS 1대

vUSER : 34

- 테스트 결과

![image](https://github.com/user-attachments/assets/6fe027f6-3389-4997-8e1d-7d03427bc010)


### 결과 분석
해당 로직은 사실 테스트하기 이전부터 성능이 나오지 않을 것이라고 예상하고 진행하였다. 따라서 기존 목표 vUSER의 1/3인 34로 테스트를 시도하였고,

테스트는 시작한 지 약 20초만에 중지되었다.

테스트 결과에서 가장 병목이 될만한 지점은 '외부 API 요청'이었다. 테스트마다 실제 토스로 요청을 보낼 수는 없으므로 대략적으로 1~2초 정도의 랜덤한 시간동안 대기하다가 처리되는 mock 메서

드를 생성하여 테스트하였고, 전체 로직이 하나의 트랜잭션으로 묶여있기 때문에 하나의 요청에서 DB 커넥션을 붙잡고 있는 시간이 급격히 길어지고 이는 DB 커넥션 풀(default 10)로 이어져 대부

분의 요청이 실패하게 되는것이다. 이를 검증하기 위해 에러 발생 로그를 확인해보았고, cloudwatch에서 아래와 같은 로그를 확인할 수 있었다.

![image](https://github.com/user-attachments/assets/78524f33-3adb-4d4f-8d30-04aed3276d75)

이러한 문제를 해결하기 위해 고민해본 해결책은 아래와 같다.
1. DB 커넥션 풀의 max size를 조절한다.

2. 처리되는 데 오랜 시간이 걸리는 외부 API 요청 부분을 별도의 트랜잭션으로 분리하여 하나의 트랜잭션에서 DB 커넥션을 너무 오래 붙잡지 않도록 수정한다.

2가지 해결책 중, DB 커넥션 풀 사이즈를 키우는 것은 근본적인 해결책이 아니라는 판단이 들었다. 단순히 사이즈를 키우게 되면 서버가 scale-out되었을 때 DB에서 허용하는 커넥션 개수를 초과하는 문제가 발생하여 새로운 서버가 동작할 수 없는 상황이 발생할 수 있다. 

따라서 2번 방법을 시도하기로 결정했고, 이를 적용하여 다시 성능테스트를 진행하였다.

## 외부 API 트랜잭션 분리

```
public void order(Request request) {
  // 트랜잭션 1
  createOrder(request) // request를 토대로 주문, 주문-상품 엔티티 생성
  reduceStock(request.getQuantity()) // quantity만큼 재고 차감. 차감 불가 시 에러 발생(비관적 락)

  // 트랜잭션 X
  PaymentResponse paymentResponse = paymentApproveRequest(request.getPaymentInfo()) // 토스페이먼츠 결제 승인 API 호출. 완료까지 평균 1.5초 소요(mock)

  // 트랜잭션 2
  createPayment(paymentResponse) // 결제 승인 결과를 토대로 결제 엔티티 생성
}
```

이렇게 외부 API를 요청하는 로직은 트랜잭션을 사용하지 않도록 변경하였고, 결제 요청 전과 후 로직에 대해 각각 트랜잭션을 부여하여 처리하도록 변경하였다.

### 성능 테스트 결과

- 테스트 스펙

WAS : t2.micro 인스턴스 1대

DB : t3.micro RDS 1대

vUSER : 34

- 테스트 결과
![image](https://github.com/user-attachments/assets/fc6ec8b5-334f-4ec1-8e8e-7beb227efd88)


- 테스트 스펙

WAS : t2.micro 인스턴스 1대

DB : t3.micro RDS 1대

vUSER : 105

- 테스트 결과
![image](https://github.com/user-attachments/assets/189603ba-da79-44a5-a95b-975f64fd4a24)

- 테스트 스펙

WAS : t2.micro 인스턴스 1대

DB : t3.micro RDS 1대

vUSER : 198

- 테스트 결과
![image](https://github.com/user-attachments/assets/56c70654-c750-4a04-a0e2-8ea40792801d)

### 결과 분석

vUSER가 34일 때 테스트를 실행한 결과 위와 같이 문제가 발생하지 않아서, 곧바로 vUSER를 105로 늘려 테스트를 진행하였다.

vUSER가 105인 상황에서도 EC2, RDS의 지표를 계속 모니터링한 결과 특별히 크게 부하가 발생하는 지점이 없어서 더 많은 요청을 감당할 수 있을 것이라고 판단했다.

따라서 vUser를 200으로 늘려 테스트를 실시했고, 여전히 안정적인 결과를 얻었다. 하지만 해당 테스트를 실시하던 중 아래와 같이 EC2 인스턴스 지표에 부하가 발생하는 것을 확인했다.
![image](https://github.com/user-attachments/assets/67ab59ec-946a-4c61-a4b0-246da046e6ec)

이처럼 CPU와 메모리 사용량이 80~90%까지 상승하는 것을 확인하였고, 수많은 API 중 하나를 수행하는데 서버의 자원이 이만큼 필요로 한다는 것은 동시에 실행되는 다른 API의 성능 하락으로 이

어지고 머지 않아 서버가 다운되는 상황까지 발생할 수 있다고 판단하였다.

따라서 EC2 인스턴스의 부하를 감소시키기 위해 scale-out을 실시하고 앞단에 로드밸런서를 붙여 요청을 분산시켰을 때 상황을 확인하고자 하였다.

## EC2 인스턴스 scale-out
### 성능 테스트 결과

- 테스트 스펙

WAS : t2.micro 인스턴스 1대 -> 3대로 증량

DB : t3.micro RDS 1대

vUSER : 198

- 테스트 결과
![image](https://github.com/user-attachments/assets/d1fb2372-71c5-4d14-983c-af363c930e05)

### 결과 분석

(모니터링 지표 누락)
지표를 캡쳐하여 업로드 한 이후 페이지를 저장하지 않아 EC2 인스턴스의 지표를 기록할 수 없지만, 결과적으로 scale-out하여 확인한 결과 CPU와 메모리 사용량 모두 최대 40%로 이전처럼 80~90%까지 웃도는 결과가 나오지 않았고 안정적인 지표를 확인할 수 있었다.

반복하는 테스트 과정에서, 이후의 성능 테스트는 클라우드 배포 환경이 아닌 로컬 환경에서 진행하는 방식으로 변경하기로 결정했다.
이유는 테스트에 사용하는 인스턴스의 성능이 프리티어 기준 너무나 좋지 않은 성능을 내보인다. 심지어 ECS 클러스터 인스턴스에 태스크를 배포하려면 최대 인스턴스 용량의 50%만 사용 가능하기 때문에, WAS가 띄워진 태스크에 할당 가능한 자원은 t2.micro 기준 0.5v CPU, 500MB Memory 이다. 이러한 제약 사항 때문에 WAS를 띄우고 안정화 되는 데 까지 걸리는 시간도 많이 걸리고,  테스트를 진행하는 과정에서 금방 서버의 자원을 최대치로 사용해버리는 문제점이 있었다.
또한 EC2, RDS모두 버스터 클래스를 사용했는데 이는 CPU가 적정치 이상 사용량이 유지될 경우 credit을 사용하여 일시적으로 해당 작업을 처리하기 때문에 성능 테스트로 측정하는 지표가 무한정 유지될 수 있다는 것을 보장할 수 없었다. credit이 모두 소진되면 작업 성능이 급격히 감소하기 때문에 반복되는 테스트로 인한 credit 소진으로 정상적인 테스트가 불가능하였다.

아래 테스트부터는 다음과 같은 스펙으로 진행한다.
Mac M2 Pro chip
- CPU : 10Core
- RAM : 16GB


## 결제 승인 후처리 비동기 EDA 적용
현재까지 구현된 주문-결제 로직은 아래와 같다.
```
public void order(Request request) {
  // 트랜잭션 1
  createOrder(request) // request를 토대로 주문, 주문-상품 엔티티 생성
  reduceStock(request.getQuantity()) // quantity만큼 재고 차감. 차감 불가 시 에러 발생(비관적 락)

  // 트랜잭션 X
  PaymentResponse paymentResponse = paymentApproveRequest(request.getPaymentInfo()) // 토스페이먼츠 결제 승인 API 호출. 완료까지 평균 1.5초 소요(mock)

  // 트랜잭션 2
  createPayment(paymentResponse) // 결제 승인 결과를 토대로 결제 엔티티 생성
}
```

위 로직에서 사용자는 외부 API 승인 결과를 응답받는 것이 굉장히 중요하지만, 결제 승인 이후의 작업에 대해서는 실시간 응답을 받을 필요는 없다. 결제 승인 결과를 응답함으로써 사용자는 결제가 정상적으로 이루어졌는지 판단할 수 있는 반면에 결제 정보가 DB에 저장되고, 주문 상태가 결제 승인으로 변경되는 등의 정보는 사용자별 주문 목록에서 주문을 조회하는 시점에서 필요한 데이터이기 때문에 실시간성을 갖지 않고 비동기적으로 처리되어도 괜찮다는 생각이었다.

따라서 이러한 결제 후처리 작업을 비동기로 처리하기 위해 아래와 같이 스프링 이벤트를 도입하였다.
```
public void order(Request request) {
  // 트랜잭션 1
  createOrder(request) // request를 토대로 주문, 주문-상품 엔티티 생성
  reduceStock(request.getQuantity()) // quantity만큼 재고 차감. 차감 불가 시 에러 발생(비관적 락)

  try {
    // 트랜잭션 X
    PaymentResponse paymentResponse = paymentApproveRequest(request.getPaymentInfo()) // 토스페이먼츠 결제 승인 API 호출. 완료까지 평균 1.5초 소요(mock)
  } catch() {
    publishPaymentFailedEvent(paymentFailedEvent) // 결제 승인 처리 중 예외 발생시 결제실패 이벤트 발행
  }
  publishPaymentApprovedEvent(paymentApprovedEvent) // 정상적으로 결제 승인 시 결제승인 이벤트 발행
}

// PaymentEventHandler
public void handlePaymentApprovedEvent(PaymentApprovedEvent event) {
  savePayment(payment) // 결제 정보 저장
  updateOrderState(PAYMENT_APPROVED) // 주문 상태를 '결제 승인'으로 변경
}

public void handlePaymentFailedEvent(PaymentFailedEvent event) {
  updateOrderState(FAILED) // 주문 상태를 '실패'로 변경
  restoreStock(quantity) // 차감되었던 재고 복구
}

```

위처럼 결제 승인 요청 로직을 try-catch 문으로 감싸서 결제 승인이 올바르게 진행되면 결제승인 이벤트를 발행하고, 예외가 발생하면 결제실패 이벤트를 발행하여 후처리를 시도한다.
메세지를 동기적으로 처리하는 경우와 비동기적으로 처리하는 경우의 성능 차이를 확인하기 위해 테스트를 진행했다.

### 결제 승인 후작업 동기 메세지 처리
- vUSER 300 테스트 결과
![image](https://github.com/user-attachments/assets/d96cabe7-cc83-4acb-a5d0-338cfe4d5fae)


- vUSER 400 테스트 결과
![image](https://github.com/user-attachments/assets/ee0537d4-a3a7-4126-88ee-c747f6ed7e92)


### 결제 승인 후작업 비동기 메세지 처리
- vUSER 300 테스트 결과
![image](https://github.com/user-attachments/assets/5d62a2a9-116f-4bb2-9cd0-43896a95e0d8)


- vUSER 400 테스트 결과
![image](https://github.com/user-attachments/assets/10568eba-9ef7-4b42-9697-006b4228c74b)


성능 테스트 결과 확연한 차이를 확인할 수 있었다.

## 주문-결제 프로세스의 안정성 보장
후처리 작업을 비동기적으로 처리함으로써 높은 성능 향상을 얻을 수 있었다. 하지만 아래와 같은 상황에 대한 대처가 필요했다.
1. 주문 생성 성공, 결제 승인 요청 실패 -> 사용자에게 주문 실패 에러 응답
2. 주문 생성 성공, 결제 승인 요청은 성공, 응답은 실패 -> 사용자에게 주문 실패 에러 응답, 결제는 승인될 수 있음
3. 주문 생성 성공, 결제 승인 결과 응답, 결제승인 이벤트 발행 실패 -> 사용자에게 주문 실패 에러 응답, 결제는 승인될 수 있음
4. 주문 생성 성공, 결제 승인 결과 응답, 결제승인 이벤트 발행 성공, 결제승인 이벤트 처리 실패 -> 사용자에게 주문 성공 응답, 결제 후처리 실패하여 데이터 누락 발생

1번의 경우에는 사용자 입장에서는 주문이 실패하였고 결제도 시도하지 않았기 떄문에 정상적인 흐름으로 볼 수 있지만, 주문 생성 과정에서 차감된 재고를 복구하는 작업이 필요하다.
2번과 3번의 경우에는 사용자 입장에서는 주문이 실패하였다는 응답은 받았는데, 실제 결제는 승인되어 돈은 빠져나가는 상황이 발생할 수 있다.
4번의 경우에는 사용자 입장에서 정상적으로 주문이 성공하였고 결제도 완료되었는데, 추후 주문 조회 시 결제 정보 및 주문 상태가 변경되어있지 않은 것을 확인할 수 있다.

이러한 상황은 트랜잭션이 분리되어 있고, 외부 API 요청을 포함하고 있기 때문에 당연하게 발생할 수 있는 상황들이지만 사용자의 돈을 다루는 로직이기 때문에 안정성을 보장해야 할 필요가 있었다.
따라서 아래와 같은 해결방안을 도출하였다.
1. 결제 후처리 작업에 재시도 로직 추가
2. Transactional Outbox Pattern 적용
3. 주기적으로 outbox 테이블을 확인하여 메세지 발행을 시도하는 배치 프로세스 적용
이러한 방법들로 주문-결제 서비스 간의 데이터 정합성을 확보하고, 결과적 일관성을 보장할 수 있도록 개선하였다. 개선한 대략적인 로직은 아래와 같다.

```
public void order(Request request) {
  // 트랜잭션 1
  createOrder(request) // request를 토대로 주문, 주문-상품 엔티티 생성
  reduceStock(request.getQuantity()) // quantity만큼 재고 차감. 차감 불가 시 에러 발생(비관적 락)
  createOutbox(outbox) // 주문에 대한 outbox 엔티티 생성. status는 READY

  try {
    // 트랜잭션 X
    PaymentResponse paymentResponse = paymentApproveRequest(request.getPaymentInfo()) // 토스페이먼츠 결제 승인 API 호출. 완료까지 평균 1.5초 소요(mock)
  } catch() {
    publishPaymentFailedEvent(paymentFailedEvent) // 결제 승인 처리 중 예외 발생시 결제실패 이벤트 발행
  }
  publishPaymentApprovedEvent(paymentApprovedEvent) // 정상적으로 결제 승인 시 결제승인 이벤트 발행
}

// PaymentEventHandler
@Retry
public void handlePaymentApprovedEvent(PaymentApprovedEvent event) {
  savePayment(payment) // 결제 정보 저장
  updateOrderState(PAYMENT_APPROVED) // 주문 상태를 '결제 승인'으로 변경
  updateOutboxStatus(DONE) // 주문에 대한 outbox 상태를 '완료'로 변경**
}

@Retry
public void handlePaymentFailedEvent(PaymentFailedEvent event) {
  updateOrderState(FAILED) // 주문 상태를 '실패'로 변경
  restoreStock(quantity) // 차감되었던 재고 복구
  updateOutboxStatus(DONE) // 주문에 대한 outbox 상태를 '완료'로 변경
}

// OrderPaymentBatch
public void handleOrderPaymentOutbox() {
  try {
    retrieveOrderPayment(orderId) // 주문 ID를 이용해 토스페이먼츠로 주문 조회 API 요청. 주문이 존재하지 않으면 PaymentNotFound 예외 발생시킴
  } catch(PaymentNotFound e) { 
    publishPaymentFailedEvent(paymentApprovedEvent) // 주문이 존재하지 않으면 결제가 이루어지지 않은 것이므로 결제 실패 이벤트 발행
  }
  publishPaymentApprovedEvent(paymentApprovedEvent) // 주문이 존재한다면 결제가 완료된 것이므로 결제 성공 이벤트 발행
}

```
이처럼 메세지를 핸들링하는 로직에는 실패 시 재시도할 수 있도록 구성하고, 주문 생성 트랜잭션 수행 시 outbox 엔티티를 저장한 후 결제 후처리 트랜잭션 수행 시 outbox 엔티티의 상태를 완료로 변경함으로써 정상적으로 주문이 생성되고 결제승인까지 성공된 요청에 대해 결과적 일관성을 제공할 수 있게 된다.

## 주문과 결제승인 로직 분리
사용자가 주문서 페이지에서 결제하기 버튼을 클릭하고 결제 위젯을 통해 
