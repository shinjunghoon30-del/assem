
# 5.9 Programming Exercises

When you write programs to solve the programming exercises, use multiple procedures when possible. Follow the style and naming conventions used in this book, unless instructed otherwise by your instructor. Use explanatory comments in your programs at the beginning of each procedure and next to nontrivial statements.

## 1. Draw Text Colors

### 문제

Write a program that displays the same string in four different colors, using a loop. Call the SetTextColor procedure from the book's link library. Any colors may be chosen, but you may find it easiest to change the foreground color.

### 정답

```asm
INCLUDE Irvine32.inc

.data
message BYTE "Hello, Assembly!", 0
colors DWORD 1, 2, 4, 14

.code
main PROC
    mov ecx, LENGTHOF colors
    mov esi, OFFSET colors

L1:
    mov eax, [esi]
    call SetTextColor

    mov edx, OFFSET message
    call WriteString
    call Crlf

    add esi, TYPE colors
    loop L1

    mov eax, 7
    call SetTextColor

    exit
main ENDP
END main
```

## 2. Linking Array Items

### 문제

Suppose you are given three data items that indicate a starting index in a list, an array of characters, and an array of link index. Write a program that traverses the links and locates the characters in their correct sequence. For each character you locate, copy it to a new array.

Sample data:

```text
start = 1
chars: H A C E B D F G
links: 0 4 5 6 2 3 7 0
```

The values copied in order to the output array would be A, B, C, D, E, F, G, H.

Declare the character array as type BYTE, and declare the links array type DWORD.

### 정답

```asm
INCLUDE Irvine32.inc

.data
start DWORD 1
chars BYTE 'H', 'A', 'C', 'E', 'B', 'D', 'F', 'G'
links DWORD 0, 4, 5, 6, 2, 3, 7, 0
output BYTE LENGTHOF chars DUP(?)

.code
main PROC
    mov esi, OFFSET chars
    mov edi, OFFSET links
    mov edx, OFFSET output

    mov ebx, start
    mov ecx, LENGTHOF chars

L1:
    mov al, [esi + ebx]
    mov [edx], al

    mov ebx, [edi + ebx * 4]

    inc edx
    loop L1

    mov BYTE PTR [edx], 0

    exit
main ENDP
END main
```

## 3. Simple Addition (1)

### 문제

Write a program that clears the screen, locates the cursor near the middle of the screen, prompts the user for two integers, adds the integers, and displays their sum.

### 정답

```asm
INCLUDE Irvine32.inc

.data
prompt1 BYTE "Enter the first integer: ", 0
prompt2 BYTE "Enter the second integer: ", 0
resultMsg BYTE "The sum is: ", 0

.code
main PROC
    call Clrscr

    mov dh, 12
    mov dl, 25
    call Gotoxy

    mov edx, OFFSET prompt1
    call WriteString
    call ReadInt
    mov ebx, eax

    mov edx, OFFSET prompt2
    call WriteString
    call ReadInt

    add eax, ebx

    call Crlf
    mov edx, OFFSET resultMsg
    call WriteString
    call WriteInt
    call Crlf

    exit
main ENDP
END main
```

## 4. Simple Addition (2)

### 문제

Use the solution program from the preceding exercise as a starting point. Let this new program repeat the same steps three times, using a loop. Clear the screen after each loop iteration.

### 정답

```asm
INCLUDE Irvine32.inc

.data
prompt1 BYTE "Enter the first integer: ", 0
prompt2 BYTE "Enter the second integer: ", 0
resultMsg BYTE "The sum is: ", 0

.code
main PROC
    mov ecx, 3

L1:
    call Clrscr

    mov edx, OFFSET prompt1
    call WriteString
    call ReadInt
    mov ebx, eax

    mov edx, OFFSET prompt2
    call WriteString
    call ReadInt

    add eax, ebx

    mov edx, OFFSET resultMsg
    call WriteString
    call WriteInt
    call Crlf

    call WaitMsg
    loop L1

    exit
main ENDP
END main
```

## 5. BetterRandomRange Procedure

### 문제

The RandomRange procedure from the Irvine32 library generates a pseudorandom integer between 0 and N - 1. Create an improved version that generates an integer between M and N - 1.

The caller passes M in EBX and N in EAX.

Sample test:

```asm
mov ebx, -300
mov eax, 100
call BetterRandomRange
```

Write a short test program that calls BetterRandomRange from a loop that repeats 50 times. Display each randomly generated value.

### 정답

```asm
INCLUDE Irvine32.inc

.code
main PROC
    call Randomize

    mov ecx, 50

L1:
    mov ebx, -300
    mov eax, 100
    call BetterRandomRange

    call WriteInt
    call Crlf

    loop L1

    exit
main ENDP

BetterRandomRange PROC
    push ebx
    push ecx
    push edx

    push ebx

    sub eax, ebx
    inc eax

    call RandomRange

    add eax, [esp]

    add esp, 4

    pop edx
    pop ecx
    pop ebx

    ret
BetterRandomRange ENDP

END main
```

## 6. Random Strings

### 문제

Create a procedure that generates a random string of length L, containing all capital letters. When calling the procedure, pass the value of L in EAX, and pass a pointer to an array of byte that will hold the random string.

Write a test program that calls your procedure 20 times and displays the strings in the console window.

### 정답

```asm
INCLUDE Irvine32.inc

.data
buffer BYTE 20 DUP(?)

.code
main PROC
    call Randomize

    mov ecx, 20

L1:
    mov eax, LENGTHOF buffer
    mov edi, OFFSET buffer
    call RandomString

    mov BYTE PTR buffer[LENGTHOF buffer - 1], 0

    mov edx, OFFSET buffer
    call WriteString
    call Crlf

    loop L1

    exit
main ENDP

RandomString PROC
    push ecx
    push edi
    push ebx

    mov ecx, eax

L1:
    mov eax, 26
    call RandomRange

    add al, 'A'
    mov [edi], al

    inc edi
    loop L1

    pop ebx
    pop edi
    pop ecx

    ret
RandomString ENDP

END main
```

## 7. Random Screen Locations

### 문제

Write a program that displays a single character at 100 random screen locations, using a timing delay of 100 milliseconds.

Hint: Use the GetMaxXY procedure to determine the current size of the console window.

### 정답

```asm
INCLUDE Irvine32.inc

.data
char BYTE '*'

.code
main PROC
    call Randomize

    mov ecx, 100

L1:
    call GetMaxXY

    movzx eax, dl
    call RandomRange
    mov dl, al

    movzx eax, dh
    call RandomRange
    mov dh, al

    call Gotoxy

    mov al, char
    call WriteChar

    mov eax, 100
    call Delay

    loop L1

    exit
main ENDP
END main
```

## 8. Color Matrix

### 문제

Write a program that displays a single character in all possible combinations of foreground and background colors (16 × 16 = 256). The colors are numbered from 0 to 15, so you can use a nested loop to generate all possible combinations.

### 정답

```asm
INCLUDE Irvine32.inc

.code
main PROC
    mov ebx, 0

OuterLoop:
    mov esi, 0

InnerLoop:
    mov eax, ebx
    shl eax, 4
    add eax, esi

    call SetTextColor

    mov al, '*'
    call WriteChar

    inc esi
    cmp esi, 16
    jl InnerLoop

    call Crlf

    inc ebx
    cmp ebx, 16
    jl OuterLoop

    mov eax, 7
    call SetTextColor

    exit
main ENDP
END main
```

## 9. Recursive Procedure

### 문제

Direct recursion is the term we use when a procedure calls itself. Write a program that calls a recursive procedure. Inside this procedure, add 1 to a counter so you can verify the number of times it executes.

Run your program with a debugger and check the counter's value. Put a number in ECX that specifies the number of times you want to allow the recursion to continue.

Using only the LOOP instruction (and no other conditional statements from later chapters), find a way for the recursive procedure to call itself a fixed number of times.

### 정답

```asm
INCLUDE Irvine32.inc

.data
counter DWORD 0

.code
main PROC
    mov ecx, 10
    call RecursiveProc

    mov eax, counter
    call WriteDec
    call Crlf

    exit
main ENDP

RecursiveProc PROC
    inc counter

    loop Recurse
    ret

Recurse:
    call RecursiveProc
    ret
RecursiveProc ENDP

END main
```

## 10. Fibonacci Generator

### 문제

Write a procedure that produces N values in the Fibonacci number series and stores them in an array of doubleword.

Input parameters should be a pointer to an array of doubleword, a counter of the number of values to generate.

Write a test program that calls your procedure, passing N = 47. The first value in the array will be 1, and the last value will be 2,971,215,073.

Use the Visual Studio debugger to open and inspect the array contents.

### 정답

```asm
INCLUDE Irvine32.inc

.data
fibArray DWORD 47 DUP(?)

.code
main PROC
    mov edi, OFFSET fibArray
    mov ecx, LENGTHOF fibArray
    call FibonacciGenerator

    exit
main ENDP

FibonacciGenerator PROC
    push eax
    push ebx
    push esi
    push ecx

    mov esi, edi

    mov DWORD PTR [esi], 1
    mov DWORD PTR [esi + 4], 1

    add esi, 8
    sub ecx, 2

L1:
    mov eax, [esi - 4]
    add eax, [esi - 8]

    mov [esi], eax

    add esi, 4
    loop L1

    pop ecx
    pop esi
    pop ebx
    pop eax

    ret
FibonacciGenerator ENDP

END main
```

## 11. Finding Multiples of K

### 문제

In a byte array of size N, write a procedure that finds all multiples of K that are less than N. Initialize the array to all zeros at the beginning of the program, and then whenever a multiple is found, set the corresponding array element to 1.

Your procedure must save and restore any registers it modifies.

Call your procedure twice, with K = 2 and again with K = 3. Let N equal 50.

### 정답

```asm
INCLUDE Irvine32.inc

.data
N = 50

arr BYTE N DUP(0)

.code
main PROC
    mov esi, OFFSET arr
    mov ecx, N
    mov ebx, 2
    call FindMultiples

    mov esi, OFFSET arr
    mov ecx, N
    mov ebx, 3
    call FindMultiples

    exit
main ENDP

FindMultiples PROC
    push eax
    push ebx
    push ecx
    push edx
    push edi

    mov edi, esi

    mov eax, ecx
    mov edx, ebx

    mov ecx, eax
    mov eax, 0

ClearArray:
    mov BYTE PTR [edi], 0
    inc edi
    loop ClearArray

    mov edi, esi
    mov ecx, eax

    mov eax, edx
    mov ecx, N

L1:
    cmp eax, N
    jge Done

    mov BYTE PTR [edi + eax], 1
    add eax, edx

    jmp L1

Done:
    pop edi
    pop edx
    pop ecx
    pop ebx
    pop eax

    ret
FindMultiples ENDP

END main
```
