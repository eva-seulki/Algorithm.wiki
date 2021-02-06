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
import java.util.Arrays;
class Solution {
    public String solution(int[] numbers) {
		// 숫자를 문자열로 변환
		String[] result = new String[numbers.length];
		for (int i = 0; i < numbers.length; i++) {
			result[i] = String.valueOf(numbers[i]);
		}

		// 정렬
		Arrays.sort(result, (o1, o2) -> (o2 + o1).compareTo(o1 + o2));

		// 0만 여러개 있는 배열의 경우 하나의 0만 리턴
		if (result[0].equals("0")) {
			return "0";
		}

		String answer = "";
		// 정렬된 문자 하나로 합치기
		for (String a : result) {
			answer += a;
		}
		return answer;
    }
}
~~~