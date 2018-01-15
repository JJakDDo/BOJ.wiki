# 자료구조 및 알고리즘
백준 온라인 저지를 풀면서 배우는 자료구조와 알고리즘을 정리해서 작성하는 페이지입니다.

### 자료구조
    
### 알고리즘
1. 거품정렬 (Bubble Sort): 서로 인접한 두개의 아이템을 비교해서 앞의 아이템이 더 크면 자리를 바꿔주는 정렬.
                             Performance: O(n^2)
                             <pre><code>for(int i=0;i<N-1;i++){
                               for(int j=0;j<N-1;j++){
                                if(A[j] > A[j+1]){
                                 temp = A[j];
                                 A[j] = A[j+1];
                                 A[j+1] = A[j];
                                }
                                else{
                                 break;
                                }
                               }
                              }</code></pre>