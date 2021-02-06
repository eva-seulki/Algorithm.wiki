## HashMap
### 1. 완주하지 못한 선수
- 레벨 : 1Lv
- 입력 데이터 : 참석자 String[], 완주자 String[]
- 출력 데이터 : String
- 문제 요점 : 참석자배열에는 있으나, 완주자 배열에는 없는 한명을 리턴한다.
- 문제 핵심 : HashMap, getOrDefault(), keySet()

~~~java
import java.util.HashMap;
class Solution {
    public String solution(String[] participant, String[] completion) {
        String answer = "";
        HashMap<String, Integer> hm = new HashMap<>();
        // 해시맵에 참석자 배열을 Put 한다. 이때, getOrDefault 메서드를 사용하여, 1로 value가 세팅이 된다.
        for (String element : participant) hm.put(element, hm.getOrDefault(element, 0) + 1);
        // 위 해시맵에 다시 완주자 배열을 Put 하는데, getOrDefault로 존재하는 경우에 value에서 1을 빼준다.
        for (String element : completion) hm.put(element, hm.get(element) - 1);
        // 해시맵의 keySet 메서드로 for 루프를 돌리면서, 0이 아닌 값을 리턴한다.
        for (String key : hm.keySet()) {
            if (hm.get(key) != 0){
                answer += key;
            }
        }
        return answer;
    }
}
~~~
### 2. 전화번호 목록
- 레벨 : 2Lv
- 입력 데이터 : 전화번호 String[]
- 출력 데이터 : Boolean
- 문제 요점 : 주어진 배열 내에 접두사가 같은 요소가 있으면 false, 없으면 true
- 문제 핵심 : 이중배열, startsWith()

~~~java
class Solution {
    public boolean solution(String[] phoneBook) {
        for(int i=0; i<phoneBook.length-1; i++) {
            for(int j=i+1; j<phoneBook.length; j++) {
                //phoneBook 앞요소가 뒷요소의 접두사인지 확인
                if(phoneBook[i].startsWith(phoneBook[j])) {return false;}
                //phoneBook 뒷요소가 앞요소의 접두사인지 확인
                if(phoneBook[j].startsWith(phoneBook[i])) {return false;}
            }
        }
        return true;
    }
}
~~~
### 2. 위장
- 레벨 : 2Lv
- 입력 데이터 : {{의상 이름, 의상 종류}} String[][]
- 출력 데이터 : Boolean
- 문제 요점 : 의상들이 담긴 2차원 배열의 다른 옷 조합의 수를 리턴
- 문제 핵심 : HashMap, Set, getOrDefault(), keySet(), 경우의 수  

~~~java
import java.util.HashMap;
import java.util.HashSet;
import java.util.Set;

class Solution {
    // String[][] clothes= {{"yellow_hat","headgear"},{"blue_sunglasses","eyewear"},{"green_turban","headgear"}};

    public int solution(String[][] clothes) {
        //곱셈을 위해 초기값은 1 
        int answer = 1; 

        HashMap<String, Integer> clothesMap = new HashMap<String, Integer>(); 
        for(int i =0; i<clothes.length; i++){
            //의상종류, 갯수
            // [{"eyewear", 1}, {"headgear", 2}]
            clothesMap.put(clothes[i][1], clothesMap.getOrDefault(clothes[i][1], 0)+1);
        }

        //의상종류
        // {"eyewear", "headgear"}
        Set<String> keySet = clothesMap.keySet(); 
        
        //경우의 수 계산
        // 1 * (1+1) * (2+1) - 1
        for(String key : keySet) {
        	answer *= clothesMap.get(key)+1; 
        }

        //아무것도 안 입는 경우의 수 제거
        return answer-1; 
    }
}
~~~
