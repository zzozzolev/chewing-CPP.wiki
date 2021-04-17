# constexpr
- `constexpr` 키워드는 객체나 함수 앞에 붙일 수 있는 키워드로, 해당 객체나 함수의 리턴값을 컴파일 타임에 값을 알 수 있다 라는 의미를 전달함.
- constant expression: 컴파일러가 컴파일 타임에 어떠한 식의 값을 결정할 수 있음.
- 값이 정수인 것을 integral constant expression 이라고 함.

# constexpr vs const
- `const`로 정의된 상수들은 굳이 컴파일 타임에 그 값을 알 필요가 없음.
  ```
  int a;
  const b = a; // b 의 값을 컴파일 타임에 알 수 는 없지만, b 의 값을 지정해주면 바꿀 수 없다는 점은 확실
  ```
- 반면에 `constexpr` 변수의 경우 반드시 오른쪽에 다른 상수식이 와야함.
- `constexpr`은 항상 `const`이지만, `const`는 `constexpr`이 아님.
- 컴파일 타임에 상수를 확실히 사용하고 싶다면 `constexpr` 키워드를 꼭 사용해야함.
- 함수의 리턴 타입에 `constexpr`을 추가한다면 조건이 맞을 때, 해당 함수의 리턴값을 컴파일 타임 상수로 만들어버릴 수 있음.
- `C++ 11`에서는 제약 사항이 많아 함수 내부에서 변수들을 정의할 수 없고, return 문은 딱 하나만 있어야만 했음.
- `C++ 14`부터는 제약 사항이 많이 완화돼서 아래와 같은 경우가 아니면 사용할 수 있음.
  - goto 문 사용
  - 예외 처리 (try 문; C++ 20 부터 가능하게 바뀌었습니다.)
  - 리터럴 타입이 아닌 변수의 정의
  - 초기화 되지 않는 변수의 정의
  - 실행 중간에 `constexpr`이 아닌 함수를 호출
- `constexpr` 함수에 인자로 컴파일 타임 상수가 아닌 값을 전달하였다면 그냥 일반 함수 처럼 동작함.
- 따라서 `constexpr`을 함수에 붙일 수 있다면 붙여주는 것이 좋음.

# 리터럴 타입
<img width="919" alt="스크린샷 2021-04-17 오후 6 05 23" src="https://user-images.githubusercontent.com/30290423/115107700-8682b580-9fa7-11eb-8c51-c9b138096130.png">

- `C++ 14`부터 `constexpr` 생성자를 지원함으로써 사용자들이 리터럴 타입들을 직접 만들 수 있게 되었음.

# constexpr 생성자
- 일반적인 `constexpr` 함수에서 적용되는 제약조건들이 모두 적용
- `constexpr` 생성자의 인자들은 반드시 리터럴 타입이여야만 하고, 해당 클래스는 다른 클래스를 가상 상속 받을 수 없음.
- `constexpr`로 생성자를 만들면 클래스를 `constexpr`로 선언할 수 있음.
  ```
  class Vector {
   public:
    constexpr Vector(int x, int y) : x_(x), y_(y) {}
  };

  int main() {
    constexpr Vector v1{1, 2};
  }
  ```
- `constexpr` 객체의 `constexpr` 멤버 함수만이 `constexpr`을 줌.

# if constexpr
- 포인터이면 `*`을 이용해서 값을 알아내고 그렇지 않으면 그냥 값을 알아내는 함수를 만들고 싶다고 하자.
- C++ 표준 라이브러리의 `<type_traits>`에서는 여러가지 템플릿 함수들을 제공하는데, 이들 중 해당 타입이 포인터 인지 아닌지 확인하는 함수도 있음.
- `std::is_pointer`는 전달한 인자 `T`가 포인터라면 value 가 `true`가 되고, 포인터가 아니면 `false`가 되는 템플릿 메타함수.
- 템플릿이 인스턴스화 되면서 생성되는 코드에 컴파일이 불가능한 부분이 발생 가능함. 예를 들어 `int`인데 `*x` 이런 식이 되기 때문임.
- 절대로 실행되지 않음에도 컴파일이 되지 않아서 오류가 발생함.
- `if constexpr`을 도입하면 깔끔히 해결 가능함.
- `if constexpr`이 참이라면 `else`에 해당하는 문장은 컴파일 되지 않고 (완전히 무시) 마찬가지로 `if constexpr`이 거짓이라면 `else`에 해당 하는 부분만 컴파일.
- `if constexpr`은 조건이 반드시 `bool`로 타입 변환될 수 있어야하는 컴파일 타임 상수식이어야만 함.
- `std::is_pointer<T>::value`가 거추장스럽다면 그냥 `std::is_pointer_v<T>`만 써도 됨.
- `C++ 20`에서 추가될 기능들 중에 `constexpr vector`와 `constexpr string`이 있음.
