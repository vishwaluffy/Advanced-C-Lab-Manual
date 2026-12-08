EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER
Aim:
To write a C program print the lowercase English word corresponding to the number
Algorithm:
1.	Start
- Initialize an integer variable n.
2.	Input Validation
3.	Switch Statement cases.
-	Case 5: Print "forty one"
-	Case 6: Print "forty two"
-	Case 13: Print "forty three"
-	...
-	Case 13: Print "forty nine"
-	Default: Print "Greater than 13"
4.	Exit the program.
 
Program:

```c
#include<stdio.h>
int main(){
    int i;
    char *arr[]={"one","two","three","four","five","six","seven","eight","nine"};
    scanf("%d",&i);
    if(i>=41 && i<=49) printf("forty %s\n",arr[i-41]);
    else if (i>49) printf("Greater than 49");
        
}
```




Output:

<img width="1920" height="1080" alt="Screenshot_2026-12-01_09_48_09" src="https://github.com/user-attachments/assets/5886c839-caee-40fd-9e95-525c9263d4f0" />







Result:
Thus, the program is verified successfully
 
EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS     IN A SINGLE  LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .
Aim:
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.
Algorithm:
1.	Start
2.	Declare char array a[50] outer loop for each digit from 0 to 3
3.	Initialize counter c to 0
4.	For each character in the string print count c for current digit, followed by a space
5.	Increment h to move to the next digit
6.	End
 
Program:

```c
#include <stdio.h>
#include <string.h>

int main() {

    char str[1000];
    int count[10] = {0};

    scanf("%s", str);

    for(int i = 0; str[i] != '\0'; i++) {
        if(str[i] >= '0' && str[i] <= '9') {
            count[str[i] - '0']++;
        }
    }

    for(int i = 0; i < 10; i++) {
        printf("%d ", count[i]);
    }

    return 0;
}
```



Output:

<img width="1920" height="1080" alt="Screenshot_2026-12-01_09_50_10" src="https://github.com/user-attachments/assets/6ee680f7-1d23-4fe4-ae45-23b4afd785ca" />








Result:
Thus, the program is verified successfully

EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.
Aim:
To write a C program to print all of its permutations in strict lexicographical order.

Algorithm:
1.	Start
2.	Declare variables s (pointer to an array of strings) and n (number of strings)

3.	Memory Allocation
Dynamically allocate memory for s to store an array of strings
4.	Input
Read the number of strings n from the user Dynamically allocate memory for each string in s
5.	Permutation Generation Loop
6.	Memory Deallocation
Free the memory allocated for each string in s Free the memory allocated for s
7.	End
 
Program:

```c
#include <stdio.h>
#include <string.h>

int next_permutation(int n, char s[][11]) {
    
    int i = n - 2;
    
    while (i >= 0 && strcmp(s[i], s[i+1]) >= 0)
        i--;
        
    if (i < 0)
        return 0;

    int j = n - 1;
    
    while (strcmp(s[j], s[i]) <= 0)
        j--;

    char temp[11];
    strcpy(temp, s[i]);
    strcpy(s[i], s[j]);
    strcpy(s[j], temp);

    int start = i + 1;
    int end = n - 1;

    while (start < end) {
        strcpy(temp, s[start]);
        strcpy(s[start], s[end]);
        strcpy(s[end], temp);
        start++;
        end--;
    }

    return 1;
}

int main() {
    
    int n;
    scanf("%d", &n);
    
    char s[n][11];

    for (int i = 0; i < n; i++)
        scanf("%s", s[i]);

    do {
        for (int i = 0; i < n; i++)
            printf("%s ", s[i]);
        printf("\n");
    } while (next_permutation(n, s));

    return 0;
}
```




Output:

<img width="1920" height="1080" alt="Screenshot_2026-12-01_09_51_03" src="https://github.com/user-attachments/assets/b3ac1852-3b41-4cc5-a18f-ebc3943f8143" />








Result:
Thus, the program is verified successfully
 
EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS
SHOWN BELOW.
Aim:
To write a C program to print a pattern of numbers from 1 to n as shown below.
Algorithm:
1.	Start
2.	Declare integer variables n, i, j, min
3.	Read the value of n from the user
4.	Calculate the length of the side of the square matrix: len = n * 2 - 1
5.	Matrix Generation Loop
6.	Calculate min as the minimum distance to the borders
7.	End
 
Program:
```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n;
    scanf("%d", &n);
    for (int i = 1 - n; i < n; i++) {
        for (int j = 1 - n; j < n; j++) {
            int max = abs(i) > abs(j) ? abs(i) : abs(j);
            printf("%d ", max + 1);
        }
        printf("\n");
    }
}

```



Output:

<img width="1920" height="1080" alt="Screenshot_2026-12-01_09_52_25" src="https://github.com/user-attachments/assets/0225687c-7e86-4bba-8f38-386a5656aec3" />





Result:
Thus, the program is verified successfully

EXP NO:10 C PROGRAM TO FIND A SQUARE  OF NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

Aim:

To write a C program that calculates the square of a number using a function that does not take any arguments, but returns the square of the number.

Algorithm:

1.	Start.
2.	Define a function square() with no parameters. This function will return an integer value.
3.	Inside the function:
o	Declare an integer variable to store the number.
o	Ask the user to input a number.
o	Calculate the square of the number (multiply the number by itself).
o	Return the squared value.
4.	In the main function:
o	Call the square() function and display the result.
5.	End.

Program:
```c
#include <stdio.h>

int square()
{
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);
    return num * num;
}

int main() {
    int result;
    result = square();
    printf("Square of the number is: %d\n", result);
    return 0;
}   
```




Output:

<img width="1898" height="855" alt="image" src="https://github.com/user-attachments/assets/b6f696b9-f96e-49f0-94c1-d7083300cb77" />






Result:
Thus, the program is verified successfully


























