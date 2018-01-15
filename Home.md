# 자료구조 및 알고리즘
백준 온라인 저지를 풀면서 배우는 자료구조와 알고리즘을 정리해서 작성하는 페이지입니다.

## 자료구조

## 알고리즘
1. **거품정렬** (Bubble Sort): <p>서로 인접한 두개의 아이템을 비교해서 앞의 아이템이 더 크면 자리를 바꿔주는 정렬.</p>
                         <p>Performance: O(N^2)</p>

```
    for(int i=0;i<N-1;i++){
        for(int j=0;j<N-1;j++){
            if(A[j] > A[j+1]){
                temp = A[j];
                A[j] = A[j+1];
                A[j+1] = temp;
            }
        }
    }
```

2. 선택정렬 (Selection Sort): <p>하나의 아이템을 리스트와 비교해서 제일 작은 아이템과 자리를 바꿔주는 정렬.</p>
                         Performance: O(N^2)
```
    for(int i=0;i<N;i++){
        min = A[i];
        for(int j=i;j<N;j++){
            if(A[j] < min){
                min = A[j];
                minIndex = j;
            }
        }
        if(A[i] > min){
            temp = A[i];
            A[i] = A[minIndex];
            A[minIndex] = temp;
        }
    }
```

3. 삽입정렬 (Insertion Sort): <p>정렬된 리스트에 아이템을 비교하면서 적당한 자리에 삽입을 하는 정렬.</p>
                         Performance: O(N^2) 
```
    for(int i=1;i<N;i++){
        temp = A[i];
        for(int j=i;j>0;j--){
            if(temp < A[j-1]){
                A[j] = A[j-1];
                if(j==1){
                    A[j-1] = temp;
                    break;
                }
            }
            else{
                A[j] = temp;
                break;
            }
        }
    }
```

3. 병합정렬 (Merge Sort): <p>- 하나의 원소가 남을때까지 리스트를 절반씩 나눈다. (Performance: O(logN)) </p>
                        <p>- 2개의 리스트를 차례대로 비교를 하고 정렬하면서 두개의 리스트를 병합한다. (Performance: O(N) </p>
                        <p>-  (첫 아이템을 비교를 해서 작은 아이템을 새로운 리스트에 삽입한다.)</p>
                         Performance: O(NlogN)

4. 퀵정렬 (Quick Sort): <p>- 
                         Performance: O(NlogN), 정렬된 상태에서 하면 -> O(N^2) 