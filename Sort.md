## 정렬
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

### 1. 가장 큰 수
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