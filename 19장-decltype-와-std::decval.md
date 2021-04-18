# decltype
- `C++ 11` 에 추가된 키워드
- `decltype(타입을 알고자 하는 식)`
- 사용 예시
  ```
  int a = 3;
  decltype(a) b = 2;
  ```
- `decltype`에 전달된 식이 괄호로 둘러쌓이지 않은 식별자 표현식(id-expression) 이라면 해당 식의 타입을 얻을 수 있음 -> 어떠한 연산을 하지 않고 단순히 객체 하나만을 가리키는 식
  - 변수의 이름
  - 함수의 이름
  - enum 이름
  - 클래스 멤버 변수
- `decltype`에 식별자 표현식이 아닌 식을 전달하면 해당 식의 값의 종류(value category)에 따라 달라짐.

# Value Category
- 헷갈리지 말아야할 것은 type과 value category는 다른 것이라는 것임.
  - `&&`는 우측값 레퍼런스이지만 value category로는 lvalue임.
- C++ 에서는 사실 총 5 가지의 값 카테고리가 존재함.
- 이를 나눌 수 있는 기준은 2가지임.
  1. 정체를 알 수 있는가?
   - 해당 식이 어떤 다른 식과 같은 것인지 아닌지를 구분 가능함.
  2. 이동 시킬 수 있는가?
   - 해당 식을 받는 이동 생성자, 이동 대입 연산자 등을 사용할 수 있어야만 함.
- `glvalue`: 정체를 알 수 있는 식
- `rvalue`: 이동 시킬 수 있는 식

| | 이동 가능 | 이동 불가능 |
|---|---|---|
| 정체 알 수 있음 | xvalue | lvalue |
| 정체 알 수 없음 | prvalue | 쓸모 없음 |

<img width="665" alt="스크린샷 2021-04-18 오후 3 33 35" src="https://user-images.githubusercontent.com/30290423/115136600-bc817180-a05b-11eb-9fc6-7fb9cd1386a3.png">

## lvalue
- 이름을 가진 대부분의 객체들은 모두 `lvalue`. 왜냐하면 `&`를 이용해 해당 객체의 주소값을 취할 수 있기 때문임.

## prvalue
- 주소값을 취할 수 없음.
- 식의 좌측에 올 수 없음.
- 우측값 레퍼런스와 상수 좌측값 레퍼런스를 초기화 하는데 사용할 수 있음.
  ```
  const int& r = 42;
  int&& rr = 42;
  // int& rrr = 42; <-- 불가능
  ```

## xvalue
- 좌측값처럼 정체가 있지만 이동도 시킬 수 있는 것들
- 우측값 레퍼런스를 리턴하는 함수의 호출

## 다시 돌아와서
- 식의 값 종류가 xvalue 라면 `decltype`는 T&& 
- 식의 값 종류가 lvalue 라면 `decltype`는 T&
- 식의 값 종류가 prvalue 라면 `decltype`는 T
- 단, 괄호를 쓰면 prvalue로 될 것 같은게 lvalue로 해석됨.
  ```
  int a;
  decltype((a)) b; // int&, lvalue
  ```

# decltype 의 쓰임새
- `auto`로 써도 되는데 `decltype`을 쓰는 이유는 `decltype`은 `auto`보다 더 정확하게 타입을 표현할 수 있기 때문임.
  - const, reference 보존
    ```
    const int i = 4;
    auto j = i; // int j = i;
    decltype(i) k = i; // const int k = i;
    ```
  - `auto`는 암시적 포인터 변환, `decltype`의 경우 배열 타입 그대로를 전달
    ```
    int arr[10];
    auto arr2 = arr; // int* arr2 = arr;
    decltype(arr) arr3; // int arr3[10];
    ```
- 템플릿을 이용한 함수에서 return 값을 결정할 때
  - `C++ 14` 이전
    ```
    template <typename T, typename U>
    void add(T t, U u, decltype(t + u)* result) {
      *result = t + u;
    }
    ```
  - `C++ 14` 부터
    ```
    template <typename T, typename U>
    auto add(T t, U u) -> decltype(t + u) {
      return t + u;
    }
    ```

# std::declval
- `C++ 11`에서 새로 추가된 `std::declval` 함수
- 키워드가 아닌 `<utilty>`에 정의된 함수
- 예를 들어서 어떤 타입T의 f라는 함수의 리턴 타입을 정의하고 싶다고 가정.
  ```
  struct A {
   int f() { return 0; }
  };

  decltype(A().f()) ret_val; // int ret_val; 이 된다.
  ```
- `decltype` 안에 들어가는 식은, 그냥 식의 형태로만 존재할 뿐 컴파일 시에, `decltype()` 전체 식이 타입으로 변환되기 때문에 `decltype` 안에 있는 식은 런타임 시에 실행되는 것이 아님.
- 물론 그렇다고 해서 `decltype` 안에 문법상 틀린 식을 전달할 수 있는 것은 아님.
- 위의 식에서 디폴트 생성자가 없으면 컴파일 에러가 남.
- 직접 생성자를 사용하는 방식은 전달되는 타입들의 생성자가 모두 같은 꼴이지 않을 경우 문제가 발생함.
- `std::declval`를 사용하면 깔끔하게 해결할 수 있음.
- `std::declval`에 타입 T 를 전달하면, T 의 생성자를 직접 호출하지 않더라도 T 가 생성된 객체를 나타낼 수 있음.
  ```
  template <typename T>
  decltype(std::declval<T>().f()) call_f_and_return(T& t) {
    return t.f();
  }
  ```
- 타입 연산에서만 사용해야지, 실제로 런타임에 사용하면 오류가 발생함.
  ```
  int main() { B b = std::declval<B>(); }
  ```
- `C++ 14` 부터는 함수의 리턴 타입을 컴파일러가 알아서 유추해주는 기능이 추가되었음. 이 경우 그냥 함수 리턴 타입을 `auto`로 지정해주면 됨.