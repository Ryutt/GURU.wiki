# Software Test Automation : 테스트 자동화

## 테스트 자동화의 장점
   - 확신 : 규격사양과 일치하여 동작하는지 확인이 가능하고, 요구사항이 충족했음을 증명하는 증거가 될 수 있다.
   - 변화에도 튼튼함 유지 : 유지보수 작업 후에 새로운 버그가 발생하지 않았음을 확인 할 수있음.
   - 프로그램 이해도 : 프로그램 내에서의 상호작용, 의존성을 확인하는데에 도움을 준다.
- 테스트 자동화 != TDD 이다.

## Test Method 정의하기
- Test Case directory : src/test/java/~
- Test Case Naming : [CLASS] + Test 
   - 해당하는 클래스에 대한 테스트라는것을 나타내기 위해 이렇게 표현함.


## Unit test 패턴
- `Given` - `When` - `Then` 패턴을 가지며, 
- `준비` - `실행` - `검증` 으로 생각하고 테스트 코드를 작성하면됨.
   - Given 에서 테스트에 필요한 Mock 객체를 정의하여 비즈니스 단에서 사용하는 이름에 `given` 을 붙여 `givenInsertRow` 등과 같이 테스트에 사용할 Mock 들을 준비한다.
   - When 에서는 검증할 메소드를 호출하여 테스트를 실행하는 과정임.
   - Then 은 When 에서 실행한 결과를 검증하는 과정을 거친다.

- Spring 에서는 테스트에 필요한 메소드를 Mocking 하여 사용해야하는경우가 있다.
   - 예들들어 `~Mapper` 의 경우가 있겠다.

## 코드 커버리지
- 코드 커버리지에는 구문 커버리지/ 분기 커버리지 등 이 있다.
- 분기문(if, while, for) 을 확인하는 분기 커버리지가 더 효율적이라고 생각함.
   - 분기문에 존재하는 로직을 확인하는것이 버그를 잡는데에 조금 더 효과적이라고 생각함.




>참고<br>
https://brunch.co.kr/@springboot/292<br>
https://kchanguk.tistory.com/39?category=887891