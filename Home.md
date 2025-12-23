# 🔮 운명

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Saga as SagaOrchestrator
    participant Kafka
    participant Product as ProductService
    participant Stock as StockService
    participant Coupon as CouponService
    participant Payment as PaymentService
    participant Cart as CartService

    Client->>Saga: 주문 생성 요청
    activate Saga
    Saga->>Saga: Saga 생성 (CREATED)
    
    Note over Saga,Product: 1단계: 상품 검증
    Saga->>Kafka: ProductValidateCommand
    Kafka->>Product: product-validate-request
    activate Product
    Product->>Product: 상품 존재 여부, 가격, 재고 확인
    Product->>Kafka: ProductValidateSuccessResult
    deactivate Product
    Kafka->>Saga: 검증 성공
    Saga->>Saga: PRODUCT_VALIDATE_SUCCESS
    
    Note over Saga,Stock: 2단계: 재고 예약
    Saga->>Kafka: StockReservationCommand
    Kafka->>Stock: stock-reservation-request
    activate Stock
    Stock->>Stock: 재고 예약 (Stock + StockReservation 생성)
    Stock->>Kafka: StockReservationSuccessEvent
    deactivate Stock
    Kafka->>Saga: 예약 성공
    Saga->>Saga: STOCK_RESERVATION_SUCCESS
    
    alt 쿠폰 사용
        Note over Saga,Coupon: 3단계: 쿠폰 검증
        Saga->>Kafka: CouponValidateCommand
        Kafka->>Coupon: coupon-validate-request
        activate Coupon
        Coupon->>Coupon: 쿠폰 유효성, 사용 가능 여부 확인
        Coupon->>Kafka: CouponValidateSuccessResult
        deactivate Coupon
        Kafka->>Saga: 검증 성공
        Saga->>Saga: COUPON_VALIDATE_SUCCESS
    end
    
    Note over Saga,Payment: 4단계: 결제 생성
    Saga->>Kafka: PaymentCreateCommand
    Kafka->>Payment: payment-create-request
    activate Payment
    Payment->>Payment: 결제 정보 생성
    Payment->>Kafka: PaymentCreateSuccessResult
    deactivate Payment
    Kafka->>Saga: 생성 성공
    Saga->>Saga: PAYMENT_CREATE_SUCCESS
    
    Note over Saga,Payment: 5단계: 결제 완료
    Saga->>Kafka: PaymentConfirmCommand
    Kafka->>Payment: payment-confirm-request
    activate Payment
    Payment->>Payment: 실제 결제 처리
    Payment->>Kafka: PaymentSuccessResult
    deactivate Payment
    Kafka->>Saga: 결제 성공
    Saga->>Saga: PAYMENT_SUCCESS
    
    Note over Saga,Cart: 6단계: 장바구니 비우기
    alt 장바구니 주문
        Saga->>Kafka: CartClearCommand
        Kafka->>Cart: cart-clear-request
        activate Cart
        Cart->>Cart: 장바구니 삭제
        Cart->>Kafka: CartClearSuccessResult
        deactivate Cart
        Kafka->>Saga: 삭제 성공
    end
    
    Note over Saga,Stock: 7단계: 주문 완료 & 재고 확정
    Saga->>Saga: ORDER_SUCCESS
    Saga->>Kafka: OrderCompletedEvent (order-create-success)
    Kafka->>Stock: order-create-success
    activate Stock
    Stock->>Stock: commitStock(orderId) - 예약 재고 확정
    
    alt 품절 상품 발생
        Stock->>Kafka: ProductSoldOutEvent
        Kafka->>Product: product-close-event
        activate Product
        Product->>Product: closeProducts() - 상품 품절 처리
        deactivate Product
    end
    deactivate Stock
    
    Saga-->>Client: 주문 완료 응답
    deactivate Saga
```