# DFS (Depth Firsth Search, 깊이 우선 탐색)
## 그래프
- 그래프는 정점과 간선으로 이루어진 자료구조의 일종임 G = (V, E)
![](https://mblogthumb-phinf.pstatic.net/MjAxNzAxMzFfMTgx/MDAxNDg1ODQzNTQ4NTgz.nh0nifj5nlyy2jx7fer2oCErJLBPlTTWh_E7UpyGf1cg.-mKQRyyDUzyHWGrRziXyi7Ptosd-kBqWhJTqt7sbNFQg.JPEG.occidere/image_6319709181485828897310.jpg?type=w800)
  
## DFS 와 BFS
![](https://t1.daumcdn.net/cfile/tistory/2254723E588084F830) 
  
- DFS는 스택을 사용, BFS는 큐를 사용함
- 구현시, 인접행렬 또는 인접리스트를 사용
- 인접행렬은 정점(V)이 n개일 때 N*N 이차원 배열로 나타낼 수 있음  
![](https://t1.daumcdn.net/cfile/tistory/2767934E588089831D)  
  
### 인접행렬  
- 인접행렬은 일반적으로 a라고 이름 지음
- a[1][5] = 1이라는 의미는 정점 1과 5의 간선이 연결되어 있다는 뜻
- 무방향이므로 a[5][1] = 1임을 알 수 있음
- 가중치를 넣고 싶으면 1 대신 가중치를 넣으면 됌  
~~~java
int[][] a = new int[n + 1][n + 1]; 

for (int i = 0; i < m; i++) { 
 int v1 = sc.nextInt(); 
 int v2 = sc.nextInt(); 

 a[v1][v2] = 1; 
 a[v2][v1] = 1; 
}
~~~  
  
### 인접리스트  
![](https://t1.daumcdn.net/cfile/tistory/234EF83558808AF411)  
- 정점에 연결된 간선들이 저장됌  
~~~java
ArrayList<Integer>[] a = (ArrayList<Integer>[]) new ArrayList[n + 1]; 
for (int i = 0; i <= n; i++) {
 a[i] = new ArrayList<>(); 
} 

for (int i = 0; i < m; i++) { 
 int v1 = sc.nextInt();
 int v2 = sc.nextInt();
 a[v1].add(v2); a[v2].add(v1); 
}
~~~
- 인접행렬의 공간복잡도는 O(v^2)이고, 인접리스트는 O(V+E)라서 인접리스트가 더 효율적임  
~~~java
// 재귀를 통한 구현  
public static void dfs(int[][] a, boolean[] c, int v) {
 int n = a.length - 1;

 c[v] = true;
 System.out.print(v + " ");

 for (int i = 1; i <= n; i++) {
  if (a[v][i] == 1 && !c[i]) { 
   dfs(a, c, i);
  } 
 }
}

// 스택을 통한 구현 
public static void dfs(int[][] a, boolean[] c, int v, boolean flag) {
 Stack<Integer> stack = new Stack<>();
 int n = a.length - 1;

 stack.push(v);
 c[v] = true;
 System.out.print(v + " ");

 while (!stack.isEmpty()) {
  int vv = stack.peek();
  flag = false;
  for (int i = 1; i <= n; i++) {
   if (a[vv][i] == 1 && !c[i]) {
    stack.push(i);
    System.out.print(i + " ");
    c[i] = true;
    flag = true;

    break; 
   } 
  }

  if (!flag) {
   stack.pop(); 
  }
 }
}
~~~  



출처: https://mygumi.tistory.com/102 [마이구미의 HelloWorld]