
# 7.10 Programming Exercises

## 1. Display ASCII Decimal

### 문제

Write a procedure named WriteScaled that outputs a decimal ASCII number with an implied decimal point.

Suppose the following number were defined as follows, where DECIMAL_OFFSET indicates that the decimal point must be inserted five positions from the right side of the number:

```asm
DECIMAL_OFFSET = 5

.data
decimal_one BYTE "100123456789765"
```

WriteScaled would display the number like this:

```text
1001234567.89765
```

When calling WriteScaled, pass the number's offset in EDX, the number length in ECX, and the decimal offset in EBX. Write a test program that passes three numbers of different sizes to the WriteScaled procedure.

### 정답

```asm
INCLUDE Irvine32.inc

.data
decimal_one BYTE "100123456789765"
decimal_two BYTE "123456"
decimal_three BYTE "987654321"

.code
main PROC
    mov edx, OFFSET decimal_one
    mov ecx, LENGTHOF decimal_one
    mov ebx, 5
    call WriteScaled
    call Crlf

    mov edx, OFFSET decimal_two
    mov ecx, LENGTHOF decimal_two
    mov ebx, 3
    call WriteScaled
    call Crlf

    mov edx, OFFSET decimal_three
    mov ecx, LENGTHOF decimal_three
    mov ebx, 2
    call WriteScaled
    call Crlf

    exit
main ENDP

WriteScaled PROC
    push eax
    push ebx
    push ecx
    push edx
    push esi
    push edi

    mov esi, edx
    mov edi, ecx

    cmp ebx, 0
    je NoDecimal

    cmp edi, ebx
    jg NormalCase

    mov al, '0'
    call WriteChar
    mov al, '.'
    call WriteChar

    mov ecx, ebx
    sub ecx, edi

LeadingZeros:
    mov al, '0'
    call WriteChar
    loop LeadingZeros

    mov ecx, edi
    mov edx, esi
    call WriteString
    jmp Done

NormalCase:
    mov ecx, edi
    sub ecx, ebx

    mov edx, esi

IntegerPart:
    mov al, [edx]
    call WriteChar
    inc edx
    loop IntegerPart

    mov al, '.'
    call WriteChar

    mov ecx, ebx

DecimalPart:
    mov al, [edx]
    call WriteChar
    inc edx
    loop DecimalPart

    jmp Done

NoDecimal:
    mov edx, esi
    mov ecx, edi
    call WriteString

Done:
    pop edi
    pop esi
    pop edx
    pop ecx
    pop ebx
    pop eax

    ret
WriteScaled ENDP

END main
```

## 2. Extended Subtraction Procedure

### 문제

Create a procedure named Extended_Sub that subtracts two binary integers of arbitrary size. The storage size of the two integers must be the same, and their size must be a multiple of 32 bits.

Write a test program that passes several pairs of integers, each at least 10 bytes long.

### 정답

```asm
INCLUDE Irvine32.inc

.data
num1 BYTE 10h, 20h, 30h, 40h, 50h
num2 BYTE 01h, 02h, 03h, 04h, 05h
result BYTE 5 DUP(?)

.code
main PROC
    mov esi, OFFSET num1
    mov edi, OFFSET num2
    mov ebx, OFFSET result
    mov ecx, LENGTHOF num1
    call Extended_Sub

    exit
main ENDP

Extended_Sub PROC
    push eax
    push ecx
    push esi
    push edi
    push ebx

    clc

L1:
    mov al, [esi]
    sbb al, [edi]
    mov [ebx], al

    inc esi
    inc edi
    inc ebx

    loop L1

    pop ebx
    pop edi
    pop esi
    pop ecx
    pop eax

    ret
Extended_Sub ENDP

END main
```

## 3. Packed Decimal Conversion

### 문제

Write a procedure named PackedToAsc that converts a 4-byte packed decimal integer to a string of ASCII decimal digits. Pass the packed integer and the address of a buffer holding the ASCII digits to the procedure.

Write a short test program that passes at least 5 packed decimal integers to your procedure.

### 정답

```asm
INCLUDE Irvine32.inc

.data
packed1 DWORD 12345678h
packed2 DWORD 23456789h
packed3 DWORD 34567890h
packed4 DWORD 45678901h
packed5 DWORD 56789012h

buffer BYTE 8 DUP(?)

.code
main PROC
    mov eax, packed1
    mov edi, OFFSET buffer
    call PackedToAsc
    mov edx, OFFSET buffer
    call WriteString
    call Crlf

    mov eax, packed2
    mov edi, OFFSET buffer
    call PackedToAsc
    mov edx, OFFSET buffer
    call WriteString
    call Crlf

    mov eax, packed3
    mov edi, OFFSET buffer
    call PackedToAsc
    mov edx, OFFSET buffer
    call WriteString
    call Crlf

    mov eax, packed4
    mov edi, OFFSET buffer
    call PackedToAsc
    mov edx, OFFSET buffer
    call WriteString
    call Crlf

    mov eax, packed5
    mov edi, OFFSET buffer
    call PackedToAsc
    mov edx, OFFSET buffer
    call WriteString
    call Crlf

    exit
main ENDP

PackedToAsc PROC
    push eax
    push ebx
    push ecx
    push edx
    push esi
    push edi

    mov esi, eax
    mov ecx, 8

L1:
    mov eax, esi
    shr eax, 28
    and al, 0Fh
    add al, '0'

    mov [edi], al
    inc edi

    shl esi, 4
    loop L1

    mov BYTE PTR [edi], 0

    pop edi
    pop esi
    pop edx
    pop ecx
    pop ebx
    pop eax

    ret
PackedToAsc ENDP

END main
```

## 4. Encryption Using Rotate Operations

### 문제

Write a procedure that performs simple encryption by rotating each plaintext byte a varying number of positions in different directions.

A negative value indicates a rotation to the left, and a positive value indicates a rotation to the right.

Example key:

```asm
key BYTE -2, 4, 1, 0, -3, 5, 2, -4, -4, 6
```

Your procedure should loop through a plaintext message and align the key to the first 10 bytes of the message. Rotate each plaintext byte by the amount indicated by its matching key array value.

Then, align the key to the next 10 bytes of the message and repeat the process.

Write a program that tests your encryption procedure by calling it twice, with different data sets.

### 정답

```asm
INCLUDE Irvine32.inc

.data
message1 BYTE "Assembly encryption test", 0
message2 BYTE "Second message for test", 0

key SBYTE -2, 4, 1, 0, -3, 5, 2, -4, -4, 6

.code
main PROC
    mov esi, OFFSET message1
    mov ecx, LENGTHOF message1 - 1
    call Encrypt

    mov edx, OFFSET message1
    call WriteString
    call Crlf

    mov esi, OFFSET message2
    mov ecx, LENGTHOF message2 - 1
    call Encrypt

    mov edx, OFFSET message2
    call WriteString
    call Crlf

    exit
main ENDP

Encrypt PROC
    push eax
    push ebx
    push ecx
    push edx
    push esi
    push edi

    mov edi, OFFSET key
    mov ebx, 0

L1:
    mov al, [esi]
    mov cl, [edi + ebx]

    cmp cl, 0
    jl RotateLeft

    ror al, cl
    jmp StoreByte

RotateLeft:
    neg cl
    rol al, cl

StoreByte:
    mov [esi], al

    inc esi
    inc ebx

    cmp ebx, LENGTHOF key
    jb SkipReset

    mov ebx, 0

SkipReset:
    loop L1

    pop edi
    pop esi
    pop edx
    pop ecx
    pop ebx
    pop eax

    ret
Encrypt ENDP

END main
```

## 5. Prime Numbers

### 문제

Write a program that generates all prime numbers between 2 and 1000, using the Sieve of Eratosthenes method.

Display all the prime values.

### 정답

```asm
INCLUDE Irvine32.inc

.data
numbers BYTE 1001 DUP(1)

.code
main PROC
    mov BYTE PTR numbers[0], 0
    mov BYTE PTR numbers[1], 0

    mov esi, 2

OuterLoop:
    cmp esi, 1000
    ja DoneSieve

    cmp numbers[esi], 0
    je NextNumber

    mov edi, esi
    add edi, esi

InnerLoop:
    cmp edi, 1000
    ja NextNumber

    mov BYTE PTR numbers[edi], 0

    add edi, esi
    jmp InnerLoop

NextNumber:
    inc esi
    jmp OuterLoop

DoneSieve:
    mov esi, 2

DisplayLoop:
    cmp esi, 1000
    ja Done

    cmp numbers[esi], 1
    jne SkipDisplay

    mov eax, esi
    call WriteDec
    call Crlf

SkipDisplay:
    inc esi
    jmp DisplayLoop

Done:
    exit
main ENDP

END main
```

## 6. Greatest Common Divisor (GCD)

### 문제

The greatest common divisor (GCD) of two integers is the largest integer that will evenly divide both integers.

Implement the GCD function in assembly language and write a test program that calls the function several times, passing different values. Display all results on the screen.

### 정답

```asm
INCLUDE Irvine32.inc

.data
promptX BYTE "Enter x: ", 0
promptY BYTE "Enter y: ", 0
resultMsg BYTE "GCD = ", 0

.code
main PROC
    mov edx, OFFSET promptX
    call WriteString
    call ReadInt
    mov ebx, eax

    mov edx, OFFSET promptY
    call WriteString
    call ReadInt

    call GCD

    mov edx, OFFSET resultMsg
    call WriteString
    call WriteDec
    call Crlf

    exit
main ENDP

GCD PROC
    push ebx
    push ecx
    push edx

    cmp eax, 0
    jge XPositive
    neg eax

XPositive:
    cmp ebx, 0
    jge YPositive
    neg ebx

YPositive:
L1:
    cmp ebx, 0
    je Done

    xor edx, edx
    div ebx

    mov eax, ebx
    mov ebx, edx

    jmp L1

Done:
    pop edx
    pop ecx
    pop ebx

    ret
GCD ENDP

END main
```

## 7. Bitwise Multiplication

### 문제

Write a procedure named BitwiseMultiply that multiplies any unsigned 32-bit integer by EAX, using only shifting and addition.

Pass the integer to the procedure in the EBX register, and return the product in the EAX register.

Write a short test program that calls the procedure and displays the product.

### 정답

```asm
INCLUDE Irvine32.inc

.data
multiplicand DWORD 25
multiplier DWORD 12

.code
main PROC
    mov ebx, multiplicand
    mov eax, multiplier

    call BitwiseMultiply

    call WriteDec
    call Crlf

    exit
main ENDP

BitwiseMultiply PROC
    push ebx
    push ecx
    push edx
    push esi

    mov esi, eax
    mov eax, 0
    mov ecx, 32

L1:
    shr esi, 1
    jnc SkipAdd

    add eax, ebx

SkipAdd:
    shl ebx, 1
    loop L1

    pop esi
    pop edx
    pop ecx
    pop ebx

    ret
BitwiseMultiply ENDP

END main
```

## 8. Add Packed Integers

### 문제

Extend the AddPacked procedure from Section 7.6.1 so that it adds two packed decimal integers of arbitrary size. Both lengths must be the same.

Write a test program that passes AddPacked several pairs of integers: 4-byte, 8-byte, and 16-byte.

Use the following registers to pass information:

- ESI - pointer to the first number
- EDI - pointer to the second number
- EDX - pointer to the sum
- ECX - number of bytes to add

### 정답

```asm
INCLUDE Irvine32.inc

.data
num1 DWORD 12345678h
num2 DWORD 11111111h
sum DWORD ?

.code
main PROC
    mov esi, OFFSET num1
    mov edi, OFFSET num2
    mov edx, OFFSET sum
    mov ecx, 4

    call AddPacked

    mov eax, sum
    call WriteHex
    call Crlf

    exit
main ENDP

AddPacked PROC
    push eax
    push ebx
    push ecx
    push esi
    push edi
    push edx

    add esi, ecx
    dec esi

    add edi, ecx
    dec edi

    add edx, ecx
    dec edx

    clc

L1:
    mov al, [esi]
    adc al, [edi]
    daa

    mov [edx], al

    dec esi
    dec edi
    dec edx

    loop L1

    pop edx
    pop edi
    pop esi
    pop ecx
    pop ebx
    pop eax

    ret
AddPacked ENDP

END main
```
