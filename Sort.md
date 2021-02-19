# 정렬  
## Comparable  
- 기본적인 정렬을 수행함, 숫자면 오름차순, 문자는 알파벳순
- Primitive type, Integer, String, List 등 모두 Comparable 인터페이스를 implement함  

### Arrays.sort();
- byte[], char[], double[], float[], int[], long[], short[] 정렬하는 방법  
~~~java
String[] s = {"b", "A", "D", "C", "a", "F"};

// 대소문자 구분한 정렬
Arrays.sort(s); // A, C, D, F, a, b

// 위 정렬된 데이터를 역순으로 출력 - 위치 바꿔주기
for(int i = 0; i < s.length/2; i++) {
 String tmp = s[i];
 s[i] = s[(s.length - 1) - i];
 s([s.length - 1) - i] = tmp;
}

// 대소문자 구분없이 정렬
Arrays.sort(s, String.CASE_INSENSITIVE_ORDER); // a, A, b, C, D, F   
~~~

### Collections.sort();
- ArrayList, LinkedList, Vector (= 즉, List 자료구조)의 정렬  
~~~java
List<String> list = new ArrayList<>();

list.add("z");
list.add("a");
list.add("A");
list.add("c");

// default : 대소문자 구분해서 정렬
Collections.sort(list); // A, a, c, z  

// 대소문자 구분없이 정렬  
Collections.sort(list, String.CASE_INSENSITIVE_ORDER); // a, A, c, z

// 대소문자 구분하여 역순 정렬 
Collections.sort(list, Collections.reverseOrder()); // z, c, a, A  
~~~

## Comparator  
- 시험에는 출제되진 않을 것 같지만,
- 오름차순이 아닌 다른 방식 정렬을 원하면 Comparator 인터페이스를 구현해서 사용한다. 
~~~java
Actor[] arr = new Actor[] {
 new Actor("박보검", 1993),
 new Actor("유승호", 1991),
 new Actor("차은우", 1996),
 new Actor("서강준", 1994)
};

Arrays.sort(arr, new Comparator<Actor>(){
 @Override
 public int compare(Actor o1, Actor o2) {
  int by1 = ((Actor) o1).birthYear;
  int by1 = ((Actor) o2).birthYear;
  return by1 > by2 ? - 1 : (by1 == by2 ? 0 : 1);
 }
});
~~~

참조 : https://makemethink.tistory.com/179

## 알고리즘 예제  
### 1. K번째 변수 (첨으로 맞춘 알고리즘.. ㅇ_ㅇ!)
- 레벨 : 1Lv
- 입력 데이터 : 주어진 int[],  조건 int[]
- 출력 데이터 : int[]
- 문제 요점 : 주어진 조건[]대로 배열을 자르고 정렬해서 해당 인덱스의 값을 int[]에 저장한다.
- 문제 핵심 : Arrays (배열 자르고, 정렬)

~~~java
import java.util.Arrays;
class Solution {
    public int[] solution(int[] array, int[][] commands) {
        int[] answer = new int[commands.length];
        int[] temp;

        for(int i = 0; i < commands.length; i ++) {
            temp = Arrays.copyOfRange(array, commands[i][0]-1, commands[i][1]);
            Arrays.sort(temp);
            answer[i] = temp[commands[i][2]-1];
        }
        return answer;
    }
}
~~~

### 2. 가장 큰 수
- 레벨 : 2Lv
- 입력 데이터 : int[]
- 출력 데이터 : String
- 문제 요점 : 1~1000의 원소로 구성된 배열 데이터를 가장 큰수로 정렬하여 String 출력
- 문제 핵심 : 함정은 숫자배열이라는 점
~~~ java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

// 모범 답안
class Solution {
    public String solution(int[] numbers) {
        String answer = "";

        List<Integer> list = new ArrayList<>();
        for(int i = 0; i < numbers.length; i++) {
            list.add(numbers[i]);
        }
        Collections.sort(list, (a, b) -> {
            String as = String.valueOf(a), bs = String.valueOf(b);
            return -Integer.compare(Integer.parseInt(as + bs), Integer.parseInt(bs + as));
        });
        StringBuilder sb = new StringBuilder();
        for(Integer i : list) {
            sb.append(i);
        }
        answer = sb.toString();
        if(answer.charAt(0) == '0') {
            return "0";
        }else {
            return answer;
        }
    }
}
~~~