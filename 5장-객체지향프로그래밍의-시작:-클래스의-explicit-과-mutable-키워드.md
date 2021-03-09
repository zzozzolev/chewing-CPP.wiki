# explicit
- implicit conversion: 명시적으로 생성하지 않더라도 컴파일러가 해당 타입에 맞는 생성자가 있으면 해당 생성자를 쓰는 것처럼 바꿔줌.
  ```
  DoSomethingWithString(MyString("abc"))
  
  // char pointer를 받는 생성자 존재
  MyString(const char* str);

  // 컴파일러는 다음과 같이 변환
  DoSomethingWithString(MyString("abc"))
  ```
- `explicit` 키워드를 통해 implicit conversion이 일어날수 없도록 만듦.