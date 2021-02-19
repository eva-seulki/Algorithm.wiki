# Stream  
- 스트림은 데이터 소스를 추상화하고 데이터를 다루는데 자주 사용되는 메서드들을 정의해놓음  

_Collection이나 Iterator 같은 인터페이스를 이용해서 컬렉션을 다루는 방식을 표준화 했지만, 각 컬렉션 클래스에는 같은 기능의 메서드들이 중복되어 정의되어있음. 예를 들면 List 정렬시 Collection.sort(), Array 정렬시 Arrays.sort()를 사용해야 함. 이러한 문제점을 해결하는 것이 Stream_   
~~~java
// 기존
String[] strArr = {"aaa", "bbb", "ccc"};
List<String> strList = Arrays.asList(strArr);  

// 스트림 생성
Stream<String> strStream1 = strList.stream();
Stream<String> strStream2 = Arrays.stream(strArr);

// 스트림 출력
strStream1.sorted().forEach(System.out::println);
strStream2.sorted().forEach(System.out::println);
~~~  

- 스트림은 데이터소스로 부터 데이터를 읽기만 할 뿐 변경하지 않음  
- 스트림은 한번 사용하면 닫혀더 다시 사용할 수 없음
- 스트림은 작업을 내부 반복으로 처리함  

출처 : https://ryan-han.com/post/java/java-stream/