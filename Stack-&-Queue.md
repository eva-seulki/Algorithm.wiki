## Queue
### 1. 다리를 지나는 트럭
- 레벨 : 2Lv
- 입력 데이터 : 다리길이 int, 다리하중 int, 트럭 무게 int[]
- 출력 데이터 : String (모두 지나는데 필요한 시간)
- 문제 요점 : 다리길이(칸)에 트럭이 지나가는데, 트럭 무게의 합이 다리하중을 넘지 않아야 하고, 한칸씩 이동할때 시간이 1씩 증가함. 총 소요시간을 구한다.
- 문제 핵심 : Queue, 트럭이 다리에 진입 후 무게를 체크해서 다리하중을 넘지 않으면 다음 칸으로 이동시 트럭 한대가 더 올라가는 방식이다.
~~~java
import java.util.LinkedList;
import java.util.Queue;
class Solution {
    public int solution(int bridge_length, int weight, int[] truck_weights) {
        int answer = 0;

        Queue<Integer> queue = new LinkedList<>();
        int max = 0;
        for(int el : truck_weights) {
            while (true) {
                // 큐가 비어있을 때 : 큐에 트럭 무게를 넣고, 맥스값에 무게 추가, 경과시간 1 증가
                if(queue.isEmpty()) {
                    // 큐가 가득차서 추가할 수 없을 때 false 반환, 요소 추가시 true 반환
                    // 반면, add 메소드는 illegalStateException 발생시킴
                    queue.offer(el);

                    max += el; // 맥스값에 트럭무게를 더함
                    answer ++; // 경과시간
                    break;
                // 큐 사이즈가 다리길이와 같아지면, 맥스값에서 큐값을 뺌
                } else if(queue.size() == bridge_length) {
                    max -= queue.poll();
                } else {
                    // 맥스값 + 트럭무게가 > 다리 하중 : 큐에 0을 추가(트럭을 더 태우지 않음)하고, 경과시간을 1 증가
                    if(max + el > weight) {
                        queue.offer(0);
                        answer++;
                    } else {
                    // 맥스값 + 트럭무게가 <= 다리 하중 : 큐에 트럭을 추가하고, 현재 태우고 있는 무게(max)에도 더하고, 경과시간(answer) 1 증가
                        queue.offer(el);
                        max += el;
                        answer++;
                        break;
                    }
                }
            }
        }

        return answer;
    }
}
~~~