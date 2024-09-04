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

전체적인 비즈니스로직의 흐름에 대한 대략적인 코드는 아래와 같다.
```
@Transactional
public void order(Request request) {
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


