
# 4.10 Programming Exercises

## 1. Converting from Big Endian to Little Endian

### 문제

Write a program using MOV instructions to copy the value from bigEndian to littleEndian, reversing the order of the bytes. The 32-bit value is understood to be 12345678h.

```asm
.data
bigEndian BYTE 12h, 34h, 56h, 78h
littleEndian DWORD ?
```

### 정답

```asm
INCLUDE Irvine32.inc

.data
bigEndian BYTE 12h, 34h, 56h, 78h
littleEndian DWORD ?

.code
main PROC
    mov al, bigEndian[3]
    mov BYTE PTR littleEndian, al

    mov al, bigEndian[2]
    mov BYTE PTR littleEndian[1], al

    mov al, bigEndian[1]
    mov BYTE PTR littleEndian[2], al

    mov al, bigEndian[0]
    mov BYTE PTR littleEndian[3], al

    exit
main ENDP
END main
```

## 2. Exchanging Pairs of Array Values

### 문제

Write a program with a loop and indexed addressing that exchanges every pair of values in an array with an even number of elements. Item i will exchange with item i+1, and item i+2 will exchange with item i+3, and so on.

### 정답

```asm
INCLUDE Irvine32.inc

.data
arr DWORD 10, 20, 30, 40, 50, 60

.code
main PROC
    mov esi, OFFSET arr
    mov ecx, LENGTHOF arr / 2

L1:
    mov eax, [esi]
    mov ebx, [esi + 4]

    mov [esi], ebx
    mov [esi + 4], eax

    add esi, 8
    loop L1

    exit
main ENDP
END main
```

## 3. Summing the Gaps between Array Values

### 문제

Write a program with a loop and indexed addressing that calculates the sum of all the gaps between successive array elements. The array elements are doublewords, sequenced in nondecreasing order.

For example, the array [0, 2, 5, 9, 10] has gaps of 2, 3, 4, and 1, whose sum equals 10.

### 정답

```asm
INCLUDE Irvine32.inc

.data
arr DWORD 0, 2, 5, 9, 10
sum DWORD 0

.code
main PROC
    mov esi, OFFSET arr
    mov ecx, LENGTHOF arr - 1
    mov eax, 0

L1:
    mov ebx, [esi + 4]
    sub ebx, [esi]

    add eax, ebx

    add esi, 4
    loop L1

    mov sum, eax

    exit
main ENDP
END main
```

## 4. Copying a Word Array to a DoubleWord Array

### 문제

Write a program that uses a loop to copy all the elements from an unsigned Word (16-bit) array into an unsigned doubleword (32-bit) array.

### 정답

```asm
INCLUDE Irvine32.inc

.data
source WORD 1000h, 2000h, 3000h, 4000h
target DWORD LENGTHOF source DUP(?)

.code
main PROC
    mov esi, OFFSET source
    mov edi, OFFSET target
    mov ecx, LENGTHOF source

L1:
    movzx eax, WORD PTR [esi]
    mov [edi], eax

    add esi, TYPE source
    add edi, TYPE target

    loop L1

    exit
main ENDP
END main
```

## 5. Fibonacci Numbers

### 문제

Write a program that uses a loop to calculate the first seven values of the Fibonacci number sequence, described by the following formula:

Fib(1) = 1

Fib(2) = 1

Fib(n) = Fib(n - 1) + Fib(n - 2)

### 정답

```asm
INCLUDE Irvine32.inc

.data
fib DWORD 7 DUP(?)

.code
main PROC
    mov DWORD PTR fib[0], 1
    mov DWORD PTR fib[4], 1

    mov esi, OFFSET fib + 8
    mov ecx, 5

L1:
    mov eax, [esi - 4]
    add eax, [esi - 8]

    mov [esi], eax

    add esi, 4
    loop L1

    exit
main ENDP
END main
```

## 6. Reverse an Array

### 문제

Use a loop with indirect or indexed addressing to reverse the elements of an integer array in place. Do not copy the elements to any other array. Use the SIZEOF, TYPE, and LENGTHOF operators to make the program as flexible as possible if the array size and type should be changed in the future.

### 정답

```asm
INCLUDE Irvine32.inc

.data
arr DWORD 10, 20, 30, 40, 50

.code
main PROC
    mov esi, OFFSET arr
    mov edi, OFFSET arr + SIZEOF arr - TYPE arr
    mov ecx, LENGTHOF arr / 2

L1:
    mov eax, [esi]
    mov ebx, [edi]

    mov [esi], ebx
    mov [edi], eax

    add esi, TYPE arr
    sub edi, TYPE arr

    loop L1

    exit
main ENDP
END main
```

## 7. Copy a String in Reverse Order

### 문제

Write a program with a loop and indirect addressing that copies a string from source to target, reversing the character order in the process. Use the following variables:

```asm
source BYTE "This is the source string", 0
target BYTE SIZEOF source DUP('#')
```

### 정답

```asm
INCLUDE Irvine32.inc

.data
source BYTE "This is the source string", 0
target BYTE SIZEOF source DUP('#')

.code
main PROC
    mov esi, OFFSET source + SIZEOF source - 2
    mov edi, OFFSET target
    mov ecx, SIZEOF source - 1

L1:
    mov al, [esi]
    mov [edi], al

    dec esi
    inc edi

    loop L1

    mov BYTE PTR [edi], 0

    exit
main ENDP
END main
```

## 8. Shifting the Elements in an Array

### 문제

Using a loop and indexed addressing, write code that rotates the members of a 32-bit integer array forward one position. The value at the end of the array must wrap around to the first position.

For example, the array [10, 20, 30, 40] would be transformed into [40, 10, 20, 30].

### 정답

```asm
INCLUDE Irvine32.inc

.data
arr DWORD 10, 20, 30, 40

.code
main PROC
    mov eax, arr[SIZEOF arr - TYPE arr]

    mov esi, OFFSET arr + SIZEOF arr - TYPE arr
    mov ecx, LENGTHOF arr - 1

L1:
    mov ebx, [esi - TYPE arr]
    mov [esi], ebx

    sub esi, TYPE arr
    loop L1

    mov arr, eax

    exit
main ENDP
END main
```
