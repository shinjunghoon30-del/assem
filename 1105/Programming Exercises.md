# 8.11 Programming Exercises

## 1. FindLargest Procedure

### 문제

Create a procedure named **FindLargest** that receives two parameters: a pointer to a signed doubleword array, and a count of the array’s length. The procedure must return the value of the largest array member in EAX. Use the PROC directive with a parameter list when declaring the procedure. Preserve all registers (except EAX) that are modified by the procedure. Write a test program that calls FindLargest and passes three different arrays of different lengths. Be sure to include negative values in your arrays. Create a PROTO declaration for FindLargest.

### 정답

```asm
INCLUDE Irvine32.inc

FindLargest PROTO,
    pArray:PTR SDWORD,
    arraySize:DWORD

.data
array1 SDWORD -15, -3, -42, -8, -19
array2 SDWORD 10, -25, 48, 0, 12, -5, 33
array3 SDWORD -100, -50, -200, -1

.code
main PROC
    INVOKE FindLargest, ADDR array1, LENGTHOF array1
    call WriteInt
    call Crlf

    INVOKE FindLargest, ADDR array2, LENGTHOF array2
    call WriteInt
    call Crlf

    INVOKE FindLargest, ADDR array3, LENGTHOF array3
    call WriteInt
    call Crlf

    exit
main ENDP

FindLargest PROC USES ecx esi,
    pArray:PTR SDWORD,
    arraySize:DWORD

    mov esi, pArray
    mov ecx, arraySize
    mov eax, [esi]
    add esi, TYPE SDWORD
    dec ecx
    jz Done

L1:
    cmp [esi], eax
    jle NextElem
    mov eax, [esi]
NextElem:
    add esi, TYPE SDWORD
    loop L1

Done:
    ret
FindLargest ENDP

END main
```

## 2. Chess Board

### 문제

Write a program that draws an $8 \times 8$ chess board, with alternating gray and white squares. You can use the SetTextColor and Gotoxy procedures from the Irvine32 library. Avoid the use of global variables, and use declared parameters in all procedures. Use short procedures that are focused on a single task.

### 정답

```asm
INCLUDE Irvine32.inc

DrawBoard PROTO,
    squareColor:BYTE

DrawRow PROTO,
    rowNum:BYTE,
    firstColor:BYTE,
    secondColor:BYTE

DrawSquare PROTO,
    xPos:BYTE,
    yPos:BYTE,
    color:BYTE

.code
main PROC
    INVOKE DrawBoard, gray
    mov eax, lightGray + (black * 16)
    call SetTextColor
    mov dh, 18
    mov dl, 0
    call Gotoxy
    exit
main ENDP

DrawBoard PROC USES ecx eax,
    squareColor:BYTE

    mov ecx, 8
    mov al, 0
RowLoop:
    test al, 1
    jnz OddRow
    INVOKE DrawRow, al, white, squareColor
    jmp NextRow
OddRow:
    INVOKE DrawRow, al, squareColor, white
NextRow:
    inc al
    loop RowLoop
    ret
DrawBoard ENDP

DrawRow PROC USES ecx eax ebx,
    rowNum:BYTE,
    firstColor:BYTE,
    secondColor:BYTE

    mov ecx, 8
    mov bl, 0
ColLoop:
    mov al, bl
    shl al, 2
    mov ah, rowNum
    shl ah, 1
    test bl, 1
    jnz OddCol
    INVOKE DrawSquare, al, ah, firstColor
    jmp NextCol
OddCol:
    INVOKE DrawSquare, al, ah, secondColor
NextCol:
    inc bl
    loop ColLoop
    ret
DrawRow ENDP

DrawSquare PROC USES eax edx,
    xPos:BYTE,
    yPos:BYTE,
    color:BYTE

    movzx eax, color
    shl eax, 4
    call SetTextColor

    mov dl, xPos
    mov dh, yPos
    call Gotoxy
    mov al, ' '
    call WriteChar
    call WriteChar
    call WriteChar
    call WriteChar

    mov dl, xPos
    mov dh, yPos
    inc dh
    call Gotoxy
    call WriteChar
    call WriteChar
    call WriteChar
    call WriteChar
    ret
DrawSquare ENDP

END main
```

## 3. Chess Board with Alternating Colors

### 문제

This exercise extends Exercise 2. Every 500 milliseconds, change the color of the colored squares and redisplay the board. Continue until you have shown the board 16 times, using all possible 4-bit background colors. (The white squares remain white throughout.)

### 정답

```asm
INCLUDE Irvine32.inc

DrawBoard PROTO,
    squareColor:BYTE

DrawRow PROTO,
    rowNum:BYTE,
    firstColor:BYTE,
    secondColor:BYTE

DrawSquare PROTO,
    xPos:BYTE,
    yPos:BYTE,
    color:BYTE

.code
main PROC
    mov ecx, 16
    mov bl, 0
ColorLoop:
    INVOKE DrawBoard, bl
    mov eax, 500
    call Delay
    inc bl
    loop ColorLoop

    mov eax, lightGray + (black * 16)
    call SetTextColor
    mov dh, 18
    mov dl, 0
    call Gotoxy
    exit
main ENDP

DrawBoard PROC USES ecx eax,
    squareColor:BYTE

    mov ecx, 8
    mov al, 0
RowLoop:
    test al, 1
    jnz OddRow
    INVOKE DrawRow, al, white, squareColor
    jmp NextRow
OddRow:
    INVOKE DrawRow, al, squareColor, white
NextRow:
    inc al
    loop RowLoop
    ret
DrawBoard ENDP

DrawRow PROC USES ecx eax ebx,
    rowNum:BYTE,
    firstColor:BYTE,
    secondColor:BYTE

    mov ecx, 8
    mov bl, 0
ColLoop:
    mov al, bl
    shl al, 2
    mov ah, rowNum
    shl ah, 1
    test bl, 1
    jnz OddCol
    INVOKE DrawSquare, al, ah, firstColor
    jmp NextCol
OddCol:
    INVOKE DrawSquare, al, ah, secondColor
NextCol:
    inc bl
    loop ColLoop
    ret
DrawRow ENDP

DrawSquare PROC USES eax edx,
    xPos:BYTE,
    yPos:BYTE,
    color:BYTE

    movzx eax, color
    shl eax, 4
    call SetTextColor

    mov dl, xPos
    mov dh, yPos
    call Gotoxy
    mov al, ' '
    call WriteChar
    call WriteChar
    call WriteChar
    call WriteChar

    mov dl, xPos
    mov dh, yPos
    inc dh
    call Gotoxy
    call WriteChar
    call WriteChar
    call WriteChar
    call WriteChar
    ret
DrawSquare ENDP

END main
```

## 4. FindThrees Procedure

### 문제

Create a procedure named **FindThrees** that returns 1 if an array has three consecutive values of 3 somewhere in the array. Otherwise, return 0. The procedure’s input parameter list contains a pointer to the array and the array’s size. Use the PROC directive with a parameter list when declaring the procedure. Preserve all registers (except EAX) that are modified by the procedure. Write a test program that calls FindThrees several times with different arrays.

### 정답

```asm
INCLUDE Irvine32.inc

FindThrees PROTO,
    pArray:PTR DWORD,
    arraySize:DWORD

.data
arr1 DWORD 1, 3, 3, 3, 5
arr2 DWORD 3, 3, 1, 3, 3
arr3 DWORD 1, 2, 4, 3, 3, 3
arr4 DWORD 3, 3

.code
main PROC
    INVOKE FindThrees, ADDR arr1, LENGTHOF arr1
    call WriteDec
    call Crlf

    INVOKE FindThrees, ADDR arr2, LENGTHOF arr2
    call WriteDec
    call Crlf

    INVOKE FindThrees, ADDR arr3, LENGTHOF arr3
    call WriteDec
    call Crlf

    INVOKE FindThrees, ADDR arr4, LENGTHOF arr4
    call WriteDec
    call Crlf

    exit
main ENDP

FindThrees PROC USES ecx edx esi,
    pArray:PTR DWORD,
    arraySize:DWORD

    mov eax, 0
    mov ecx, arraySize
    cmp ecx, 3
    jb Done

    mov esi, pArray
    mov edx, 0

L1:
    cmp DWORD PTR [esi], 3
    jne ResetCount
    inc edx
    cmp edx, 3
    je Found
    jmp NextElem

ResetCount:
    mov edx, 0

NextElem:
    add esi, TYPE DWORD
    loop L1
    jmp Done

Found:
    mov eax, 1

Done:
    ret
FindThrees ENDP

END main
```

## 5. DifferentInputs Procedure

### 문제

Write a procedure named DifferentInputs that returns EAX = 1 if the values of its three input parameters are all different; otherwise, return with EAX = 0. Use the PROC directive with a parameter list when declaring the procedure. Create a PROTO declaration for your procedure, and call it five times from a test program that passes different inputs.

### 정답

```asm
INCLUDE Irvine32.inc

DifferentInputs PROTO,
    val1:DWORD,
    val2:DWORD,
    val3:DWORD

.code
main PROC
    INVOKE DifferentInputs, 1, 2, 3
    call WriteDec
    call Crlf

    INVOKE DifferentInputs, 5, 5, 2
    call WriteDec
    call Crlf

    INVOKE DifferentInputs, 7, 4, 7
    call WriteDec
    call Crlf

    INVOKE DifferentInputs, 9, 8, 8
    call WriteDec
    call Crlf

    INVOKE DifferentInputs, 4, 4, 4
    call WriteDec
    call Crlf

    exit
main ENDP

DifferentInputs PROC,
    val1:DWORD,
    val2:DWORD,
    val3:DWORD

    mov eax, val1
    cmp eax, val2
    je NotDifferent
    cmp eax, val3
    je NotDifferent
    mov eax, val2
    cmp eax, val3
    je NotDifferent

    mov eax, 1
    ret

NotDifferent:
    mov eax, 0
    ret
DifferentInputs ENDP

END main
```

## 6. Exchanging Integers

### 문제

Create an array of randomly ordered integers. Using the Swap procedure from Section 8.4.6 as a tool, write a loop that exchanges each consecutive pair of integers in the array.

### 정답

```asm
INCLUDE Irvine32.inc

Swap PROTO,
    pValX:PTR DWORD,
    pValY:PTR DWORD

.data
array DWORD 14, 7, 29, 3, 88, 42, 19, 61

.code
main PROC
    mov esi, OFFSET array
    mov ecx, LENGTHOF array
    shr ecx, 1

L1:
    mov edi, esi
    add edi, TYPE DWORD
    INVOKE Swap, esi, edi
    add esi, TYPE DWORD * 2
    loop L1

    mov esi, OFFSET array
    mov ecx, LENGTHOF array
PrintLoop:
    mov eax, [esi]
    call WriteDec
    mov al, ' '
    call WriteChar
    add esi, TYPE DWORD
    loop PrintLoop
    call Crlf

    exit
main ENDP

Swap PROC USES eax esi edi,
    pValX:PTR DWORD,
    pValY:PTR DWORD

    mov esi, pValX
    mov edi, pValY
    mov eax, [esi]
    xchg eax, [edi]
    mov [esi], eax
    ret
Swap ENDP

END main
```

## 7. Greatest Common Divisor

### 문제

Write a recursive implementation of Euclid’s algorithm for finding the greatest common divisor (GCD) of two integers. Descriptions of this algorithm are available in algebra books and on the Web. Write a test program that calls your GCD procedure five times, using the following pairs of integers: (5,20), (24,18), (11,7), (432,226), (26,13). After each procedure call, display the GCD.

### 정답

```asm
INCLUDE Irvine32.inc

GCD PROTO,
    x:DWORD,
    y:DWORD

.code
main PROC
    INVOKE GCD, 5, 20
    call WriteDec
    call Crlf

    INVOKE GCD, 24, 18
    call WriteDec
    call Crlf

    INVOKE GCD, 11, 7
    call WriteDec
    call Crlf

    INVOKE GCD, 432, 226
    call WriteDec
    call Crlf

    INVOKE GCD, 26, 13
    call WriteDec
    call Crlf

    exit
main ENDP

GCD PROC USES edx,
    x:DWORD,
    y:DWORD

    mov eax, x
    mov edx, 0
    div y
    cmp edx, 0
    je BaseCase

    INVOKE GCD, y, edx
    ret

BaseCase:
    mov eax, y
    ret
GCD ENDP

END main
```

## 8. Counting Matching Elements

### 문제

Write a procedure named **CountMatches** that receives points to two arrays of signed doublewords, and a third parameter that indicates the length of the two arrays. For each element $x_i$ in the first array, if the corresponding $y_i$ in the second array is equal, increment a count. At the end, return a count of the number of matching array elements in EAX. Write a test program that calls your procedure and passes pointers to two different pairs of arrays. Use the INVOKE statement to call your procedure and pass stack parameters. Create a PROTO declaration for CountMatches. Save and restore any registers (other than EAX) changed by your procedure.

### 정답

```asm
INCLUDE Irvine32.inc

CountMatches PROTO,
    pArray1:PTR SDWORD,
    pArray2:PTR SDWORD,
    arraySize:DWORD

.data
arr1A SDWORD 10, -5, 20, 30, -15
arr1B SDWORD 10, 5, 20, 40, -15

arr2A SDWORD 1, 2, 3, 4
arr2B SDWORD 1, 2, 3, 4

.code
main PROC
    INVOKE CountMatches, ADDR arr1A, ADDR arr1B, LENGTHOF arr1A
    call WriteDec
    call Crlf

    INVOKE CountMatches, ADDR arr2A, ADDR arr2B, LENGTHOF arr2A
    call WriteDec
    call Crlf

    exit
main ENDP

CountMatches PROC USES ecx edx esi edi,
    pArray1:PTR SDWORD,
    pArray2:PTR SDWORD,
    arraySize:DWORD

    mov eax, 0
    mov ecx, arraySize
    cmp ecx, 0
    je Done

    mov esi, pArray1
    mov edi, pArray2

L1:
    mov edx, [esi]
    cmp edx, [edi]
    jne NextElem
    inc eax
NextElem:
    add esi, TYPE SDWORD
    add edi, TYPE SDWORD
    loop L1

Done:
    ret
CountMatches ENDP

END main
```

## 9. Counting Nearly Matching Elements

### 문제

Write a procedure named **CountNearMatches** that receives pointers to two arrays of signed doublewords, a parameter that indicates the length of the two arrays, and a parameter that indicates the maximum allowed difference (called **diff**) between any two matching elements. For each element $x_i$ in the first array, if the difference between it and the corresponding $y_i$ in the second array is less than or equal to **diff**, increment a count. At the end, return a count of the number of nearly matching array elements in EAX. Write a test program that calls CountNearMatches and passes pointers to two different pairs of arrays. Use the INVOKE statement to call your procedure and pass stack parameters. Create a PROTO declaration for CountMatches. Save and restore any registers (other than EAX) changed by your procedure.

### 정답

```asm
INCLUDE Irvine32.inc

CountNearMatches PROTO,
    pArray1:PTR SDWORD,
    pArray2:PTR SDWORD,
    arraySize:DWORD,
    diff:SDWORD

.data
arr1A SDWORD 10, -5, 22, 30, -12
arr1B SDWORD 12, -2, 20, 40, -15

arr2A SDWORD 100, 200, 300, 400
arr2B SDWORD 105, 190, 301, 415

.code
main PROC
    INVOKE CountNearMatches, ADDR arr1A, ADDR arr1B, LENGTHOF arr1A, 3
    call WriteDec
    call Crlf

    INVOKE CountNearMatches, ADDR arr2A, ADDR arr2B, LENGTHOF arr2A, 10
    call WriteDec
    call Crlf

    exit
main ENDP

CountNearMatches PROC USES ecx edx esi edi,
    pArray1:PTR SDWORD,
    pArray2:PTR SDWORD,
    arraySize:DWORD,
    diff:SDWORD

    mov eax, 0
    mov ecx, arraySize
    cmp ecx, 0
    je Done

    mov esi, pArray1
    mov edi, pArray2

L1:
    mov edx, [esi]
    sub edx, [edi]
    jns CheckDiff
    neg edx
CheckDiff:
    cmp edx, diff
    jg NextElem
    inc eax
NextElem:
    add esi, TYPE SDWORD
    add edi, TYPE SDWORD
    loop L1

Done:
    ret
CountNearMatches ENDP

END main
```

## 10. Show Procedure Parameters

### 문제

Write a procedure named **ShowParams** that displays the address and hexadecimal value of the 32-bit parameters on the runtime stack of the procedure that called it. The parameters are to be displayed in order from the lowest address to the highest. Input to the procedure will be a single integer that indicates the number of parameters to display. For example, suppose the following statement in main calls **MySample**, passing three arguments:

```asm
INVOKE MySample, 1234h, 5000h, 6543h
```

Next, inside **MySample**, you should be able to call ShowParams, passing the number of parameters you want to display:

```asm
MySample PROC first:DWORD, second:DWORD, third:DWORD
paramCount = 3
call ShowParams, paramCount
```

ShowParams should display output in the following format:

```text
Stack parameters:
---------------------------
Address 0012FF80 = 00001234
Address 0012FF84 = 00005000
Address 0012FF88 = 00006543
```

### 정답

```asm
INCLUDE Irvine32.inc

MySample PROTO,
    first:DWORD,
    second:DWORD,
    third:DWORD

ShowParams PROTO,
    numParams:DWORD

.data
strHeader BYTE "Stack parameters:", 0Dh, 0Ah
          BYTE "---------------------------", 0Dh, 0Ah, 0
strAddr   BYTE "Address ", 0
strEq     BYTE " = ", 0

.code
main PROC
    INVOKE MySample, 1234h, 5000h, 6543h
    exit
main ENDP

MySample PROC,
    first:DWORD,
    second:DWORD,
    third:DWORD

    paramCount = 3
    INVOKE ShowParams, paramCount
    ret
MySample ENDP

ShowParams PROC USES eax ecx edx esi,
    numParams:DWORD

    mov edx, OFFSET strHeader
    call WriteString

    mov esi, [ebp]
    add esi, 8
    mov ecx, numParams
    cmp ecx, 0
    je Done

L1:
    mov edx, OFFSET strAddr
    call WriteString

    mov eax, esi
    call WriteHex

    mov edx, OFFSET strEq
    call WriteString

    mov eax, [esi]
    call WriteHex
    call Crlf

    add esi, 4
    loop L1

Done:
    ret
ShowParams ENDP

END main
```
