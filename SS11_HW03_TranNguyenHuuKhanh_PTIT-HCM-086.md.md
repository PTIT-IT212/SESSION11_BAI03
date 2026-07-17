# HW03
## Vì sao prompt cũ thất bại
AI không biết Business Rule nên không phát hiện lỗi toán tử.

## Prompt
```text
Đóng vai Senior Java Developer.
Business Rule:
Đơn >=500000 được freeship.
Hãy tìm lỗi logic, giải thích và refactor theo Clean Code.
```

## Refactor
```java
public boolean isFreeShip(Order order){
    return order.getTotalAmount()>=500000;
}
```
