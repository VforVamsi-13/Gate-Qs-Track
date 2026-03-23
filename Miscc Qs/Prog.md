# Pointers

GO 2025 FLT 7
Q14

```
psedocode

main(){
int a[2][2] = {{1,2},{3,4}};
int (*p) [2] [2];
p = &a;
printf("%d",(*p)[0][0]);

}
```

Ans : 1
You thought `None of the above`

---
# [GO Classes CS 2026 | All India Mock Test 1 | Question: 23](https://gateoverflow.in/504762/go-classes-cs-2026-all-india-mock-test-1-question-23)

  
Consider the following C program.

```
1. #include <stdio.h>
2. int main () {
3. int a[3][3] = {
4. {3, 5, 7},
5. {2, 4, 6},
6. {8, 9, 10}
7. };

9. printf("%d", *(*a + (a[0][0] == 3)));

11. return 0;
12. }
```
The output of the program is _______.

5, not 2.

![](https://gateoverflow.in/?qa=blob&qa_blobid=4047989742131675400)

---