# C++ 템플릿(template)
- 클래스 템플릿 인스턴스화: 클래스 템플릿에 인자를 전달해서 실제 코드를 생성하는 것

## template specialization
- 일부 경우에 대해서 따로 처리하는 것.
- 특수화 하고 싶은 부분에 원하는 타입을 전달하고 위에는 일반적인 템플릿을 사용하면 됨.
  ```
  template <typename B>
  class test<int, B, double> {};
  ```
- 전달하는 템플릿 인자가 없더라도 특수화 하고 싶으면 `template<>`이라도 남겨줘야 함.

## function template
- 템플릿 함수 정의
```
template <typename T> T max(T& a, T& b) {
return a > b ? a : b; }
```
- 템플릿 함수가 인스턴스화 되는 부분은 `max(a, b)`가 호출되는 부분임.
- 클래스 인스턴스화와 달리 `<>` 하는 부분이 없음. 왜냐면 컴파일러가 타입을 보고 알아서 해주기 때문임.
- 만약 특정 인스턴스에 메서드가 존재하지 않는다면 런타임이 아니라 컴파일 타임에 오류를 알 수 있음.

## function object - functor
- 함수는 아니지만 함수인 척을 하는 객체 -> function object
- 기본 동작 방식의 경우 인자로 functor를 받지 않고 다른 함수를 적용하고 싶다면 인자로 functor를 받음.
```
template <typename Cont> 
void bubble_sort(Cont& cont)

template <typename Cont, typename Comp>
void bubble_sort(Cont& cont, Comp& comp)

struct Comp1 {
bool operator()(int a, int b) { return a > b; }
};

struct Comp2 {
bool operator()(int a, int b) { return a < b; }
};
```
- C++ 표준 라이브러리도 이와 같이 작성돼있음.
- 다른 방법으로 함수 포인터가 있지만 함수 포인터의 경우 컴파일러가 최적화를 하지 못함. Functor의 경우, 인라인화 시켜서 빠르게 처리함.

## non-type template arguments
- type이 아닌 인자도 전달할 수 있음. 다만 [여기](https://en.cppreference.com/w/cpp/language/template_parameters)에 나와있는 것처럼 타입에 제한이 있음.
- 템플릿 인자를 가장 많이 활용하는 예시는 컴파일 타입에 값들이 정해져야 하는 것들 ex) 배열의 크기
- C++11부터 제공되는 `std::array` 이용하면 됨.
- `std::array<type, size>`를 사용하면 이것 자체가 타입이므로 함수에서 인자로 받을 때 템플릿을 이용하는 게 좋음.
```
#include <array>
#include <iostream>

template <typename T>
void print_array(const T& arr) {
for (int i = 0; i < arr.size(); i++) { std::cout << arr[i] << " "; }
  std::cout << std::endl;
}

int main() {
  std::array<int, 5> arr = {1, 2, 3, 4, 5}; 
  std::array<int, 7> arr2 = {1, 2, 3, 4, 5, 6, 7};
  std::array<int, 3> arr3 = {1, 2, 3};
  print_array(arr);
  print_array(arr2);
  print_array(arr3);
}
```

## 디폴트 템플릿 인자
- 함수의 디폴트 인자처럼 템플릿에서도 디폴트 인자를 설정할 수 있음.
  ```
  template <typename T, int num = 5>
  ```
- 타입도 디폴트로 지정이 가능함.
  ```
  template <typename T> struct Compare {
      bool operator()(const T& a, const T& b) const { return a < b; }
  };

  template <typename T, typename Comp = Compare<T>>
  T Min(T a, T b) {
    Comp comp;
    if (comp(a, b)) {
      return a;
    }
  ```
- [Template argument deduction](https://en.cppreference.com/w/cpp/language/template_argument_deduction)

# 가변 길이 템플릿

## 가변 길이 템플릿
- 임의의 개수의 인자를 받는 함수를 구현 가능함.
  - template parameter pack: `typename... Types`
  - function parameter pack: `void print(T arg, Types... args)`
  - variable parameter pack: `args...`
  - 0개 이상의 인자를 표현함.
- 파라미터 팩이 없는 함수의 우선순위가 높음.
- 재귀적으로 템플릿 함수를 사용하는 경우 맨 마지막에는 인자를 하나만 받는 함수를 호출하기 때문에 템플릿 함수를 그 다음에 정의해야함.
  ```
  template <typename T>
  void print(T arg) {
    std::cout << arg << std::endl;
  }
  
  template <typename T, typename... Types>
  void print(T arg, Types... args) {
    std::cout << arg << ", ";
    print(args...);
  }
  ```

## sizeof...
- `sizeof...`: 전체 인자의 개수를 리턴함.

## Fold Expression
- C++17에 추가됨.
- 가변 길이 템플릿과 달리 베이스 케이스를 꼭 안 만들어줘도 됨.
- Fold 식을 쓸 때 꼭 `()`로 감싸줘야함.
- 표현식은 [여기](https://en.cppreference.com/w/cpp/language/fold)를 참고함.
- 만약 하나씩 함수를 적용해주고 싶다면 다음처럼 함.
  ```
  template <typename T, typename... Ints>
  void do_many_things(const T& t, Ints... nums) {
     (function(nums), ... );
  }

  // 실제로는
  function(nums[0]);
  function(nums[1]);
  ```

# 템플릿 메타프로그래밍
- generic programming: 타입이 마치 인자인 것처럼 사용하는 것.
- 배열 템플릿으로 생성자, 함수에서 나타내는 법.
  ```
  template <typename T, unsigned int N>
  Array(T (&arr)[N]) {
  }
  ```
- 서로 다른 인자를 넘겨주면 서로 다른 클래스임.
- 메타 프로그래밍: 컴파일 타임에 생성되는 코드로 프로그래밍을 하는 것.

## TMP를 쓰는 이유
- 컴파일 타임에 모든 연산이 끝나기 때문에 프로그램 실행 속도를 향상 시킬 수 있음.
- 컴파일 타임에 여러 오류들을 잡아낼 수 있음.

## 타입을 알아서 추측해라! - auto 키워드
- 컴파일러가 타입을 정확히 알아낼 수 있는 경우 굳이 그 길고 긴 타입을 적지 않고 간단히 auto로 표현 할 수 있음.
- 복잡한 타입 이름의 경우, 그 타입을 쉽게 추측할 수 있다면 auto 키워드를 활용하는 것도 좋음.
- auto 키워드에 들어갈 타입을 추측하는 방법은 템플릿에서 들어갈 타입을 추측하는 방법과 같음.
- 참고: [the-new-keyword-auto-when-should-it-be-used-to-declare-a-variable-type](https://stackoverflow.com/questions/6900459/the-new-keyword-auto-when-should-it-be-used-to-declare-a-variable-type)