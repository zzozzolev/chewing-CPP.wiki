# 의미
- private 냐 public 이냐에 관계 없이 객체의 어떤 정보라도 접근 가능함.

# 클래스
- 함수뿐만 아니 다른 클래스에도 지정 가능함.
- friend를 선언한 클래스에 대한 것만 접근 가능함. 그 반대는 허용하지 않음.
  - B에서 A의 private 변수에 접근 가능하지만 A는 B의 private 변수에 접근 불가능함.
  ```
  class A {
    private:
     int x;
     
     friend B;
  };
  class B {
    private:
     int y;    
  };
  ```