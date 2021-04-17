# 유니폼 초기화
- 생성자를 호출하기 위해 `()`를 사용하는 대신에 `{}`를 사용하면 됨.
- 디폴트 생성자 호출할 때 `()`를 이용하면 warning이 뜨면서 안 되지만 `{}`는 가능함.
  ```
  test.cpp:12:8: warning: empty parentheses interpreted as a function declaration [-Wvexing-parse]
    A a();

  A a{}; // ok
  ```
- 일부 암시적 타입 변환들을 불허함. 이들은 전부 데이터 손실이 있는 (Narrowing) 변환
  ```
  class A {
   public:
    A(int x) { std::cout << "A 의 생성자 호출!" << std::endl; }
  };

  int main() {
    A a(3.5); // Narrow-conversion 가능
    A b{3.5}; // Narrow-conversion 불가
  }
  ```
- `{}`를 이용한 생성의 또 다른 쓰임새로 함수 리턴 시에 굳이 생성하는 객체의 타입을 다시 명시 하지 않아도 됨.
  ```
  class A {
   public:
    A(int x, double y) { std::cout << "A 생성자 호출" << std::endl; }
  };

    A func() {
      return {1, 2.3}; // A(1, 2.3) 과 동일
    }
  ```

# 이니셜라이저 리스트
- 생성자에 `std::initializer_list`를 명시해주면 이니셜라이저 리스트를 사용할 수 있음. 단, `()`를 사용해서 생성자를 호출하면 사용할 수 없음.
  ```
  class A {
   public:
    A(std::initializer_list<int> l) {
     ...
    }
  };
  
  int main() { A a = {1, 2, 3, 4, 5}; }
  ```
- 컨테이너에 이니셜라이저 리스트로 값을 전달할 수 있음.

## 사용시 주의할 점
- `{}`를 이용해서 객체를 생성할 경우 생성자 오버로딩시에 해당 함수가 최우선으로 고려됨.
   ```
   A(int x, double y) {}
   A(std::initializer_list<int> lst) {}
   
   // main
   A b{3, 1.5}; // compile error. 1.5가 int로 narrow conversion이 일어남.
   ```
- 타입 변환 자체가 불가능한 경우 발생하지 않음. 예를 들면 생성자 인자로 string을 받고 int, double을 넘겨주는 경우.

## auto
- `C++ 11`에서는 인자가 하나여도 모두 `std::initializer<T>`로 해석함.
     ```
     auto a = {1}; // std::initializer_list<int>
     auto b{1}; // std::initializer_list<int>
     auto c = {1, 2}; // std::initializer_list<int>
     auto d{1, 2}; // std::initializer_list<int>
     ```
- `C++ 17`부터는 두 가지 형태로 구분해 해석함.
  - auto x = {arg1, arg2...} 형태의 경우 arg1, arg2 ... 들이 모두 같은 타입이라면 x 는 std::initializer_list<T> 로 추론
  - auto x {arg1, arg2, ...} 형태의 경우 만일 인자가 단 1 개라면 인자의 타입으로 추론되고, 여러 개일 경우 오류를 발생
- string literal을 그냥 적으면 `std::string`이 아니라 `const char*`로 해석되므로 리터럴 연산자로 명시해줘야함.
  ```
  auto list = {"a", "b", "cc"}; // const char*

  using namespace std::literals;
  auto list = {"a"s, "b"s, "c"s}; // std::string
  ```