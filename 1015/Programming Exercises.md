
# 6.11 Programming Exercises

## 1. Filling an Array

### 문제

Create a procedure that fills an array of doublewords with N random integers, making sure the values fall within the range j...k, inclusive. When calling the procedure, pass a pointer to the array that will hold the data, pass N, and pass the values of j and k. Preserve all register values between calls to the procedure. Write a test program that calls the procedure twice, using different values for j and k.

### 정답

```asm
INCLUDE Irvine32.inc

.data
array DWORD 10 DUP(?)
lowerBound DWORD ?
upperBound DWORD ?
rangeValue DWORD ?

.code
main PROC
    call Randomize

    mov edi, OFFSET array
    mov ecx, LENGTHOF array
    mov ebx, 1
    mov edx, 20
    call FillArray

    mov edi, OFFSET array
    mov ecx, LENGTHOF array
    mov ebx, 50
    mov edx, 100
    call FillArray

    exit
main ENDP

FillArray PROC
    push eax
    push ebx
    push ecx
    push edx
    push esi
    push edi

    mov lowerBound, ebx
    mov upperBound, edx

    mov eax, edx
    sub eax, ebx
    inc eax
    mov rangeValue, eax

    mov esi, edi

L1:
    mov eax, rangeValue
    call RandomRange

    add eax, lowerBound
    mov [esi], eax

    add esi, TYPE DWORD
    loop L1

    pop edi
    pop esi
    pop edx
    pop ecx
    pop ebx
    pop eax

    ret
FillArray ENDP

END main
```

## 2. Summing Array Elements in a Range

### 문제

Create a procedure that returns the sum of all array elements falling within the range j...k (inclusive). Write a test program that calls the procedure twice, passing a pointer to a signed doubleword array, the size of the array, and the values of j and k. Return the sum in the EAX register, and preserve all other register values between calls to the procedure.

### 정답

```asm
INCLUDE Irvine32.inc

.data
array SDWORD -5, 10, 20, -10, 30, 40, 50

.code
main PROC
    mov esi, OFFSET array
    mov ecx, LENGTHOF array
    mov ebx, 10
    mov edx, 40
    call SumRange
    call WriteInt
    call Crlf

    mov esi, OFFSET array
    mov ecx, LENGTHOF array
    mov ebx, -10
    mov edx, 20
    call SumRange
    call WriteInt
    call Crlf

    exit
main ENDP

SumRange PROC
    push ebx
    push ecx
    push edx
    push esi
    push edi

    mov edi, ecx
    mov eax, 0

L1:
    mov ecx, [esi]

    cmp ecx, ebx
    jl SkipItem

    cmp ecx, edx
    jg SkipItem

    add eax, ecx

SkipItem:
    add esi, TYPE SDWORD
    dec edi
    jnz L1

    pop edi
    pop esi
    pop edx
    pop ecx
    pop ebx

    ret
SumRange ENDP

END main
```

## 3. Test Score Evaluation

### 문제

Create a procedure named CalcGrade that receives an integer value between 0 and 100, and returns a single capital letter in the AL register. Preserve all other register values between calls to the procedure.

The letter returned by the procedure should be according to the following ranges:

| Score Range | Letter Grade |
|---|---|
| 90 to 100 | A |
| 80 to 89 | B |
| 70 to 79 | C |
| 60 to 69 | D |
| 0 to 59 | F |

Write a test program that generates 10 random integers between 50 and 100, inclusive. Each time an integer is generated, pass it to the CalcGrade procedure.

### 정답

```asm
INCLUDE Irvine32.inc

.data
score DWORD ?
gradeMsg BYTE "Grade: ", 0

.code
main PROC
    call Randomize
    mov ecx, 10

L1:
    mov eax, 51
    call RandomRange
    add eax, 50

    mov score, eax
    call WriteDec
    call Crlf

    call CalcGrade

    mov edx, OFFSET gradeMsg
    call WriteString
    call WriteChar
    call Crlf

    loop L1

    exit
main ENDP

CalcGrade PROC
    push ebx
    push ecx
    push edx
    push esi
    push edi

    cmp eax, 90
    jae GradeA

    cmp eax, 80
    jae GradeB

    cmp eax, 70
    jae GradeC

    cmp eax, 60
    jae GradeD

    mov al, 'F'
    jmp GradeDone

GradeA:
    mov al, 'A'
    jmp GradeDone

GradeB:
    mov al, 'B'
    jmp GradeDone

GradeC:
    mov al, 'C'
    jmp GradeDone

GradeD:
    mov al, 'D'

GradeDone:
    pop edi
    pop esi
    pop edx
    pop ecx
    pop ebx

    ret
CalcGrade ENDP

END main
```


## 4. College Registration

### 문제

Using the College Registration example from Section 6.7.3 as a starting point, do the following:

- Recode the logic using CMP and conditional jump instructions instead of the .IF and .ELSEIF directives.
- Perform range checking on the credits value; it cannot be less than 1 or greater than 30. If an invalid entry is discovered, display an appropriate error message.
- Prompt the user for the grade average and credits values.
- Display a message that shows the outcome of the evaluation, such as "The student can register" or "The student cannot register".

### 정답

```asm
INCLUDE Irvine32.inc

.data
promptGPA BYTE "Enter grade average (0-4): ", 0
promptCredits BYTE "Enter credits (1-30): ", 0
errorMsg BYTE "Invalid credits value.", 0
canRegister BYTE "The student can register.", 0
cannotRegister BYTE "The student cannot register.", 0

gpa DWORD ?
credits DWORD ?

.code
main PROC
    mov edx, OFFSET promptGPA
    call WriteString
    call ReadInt
    mov gpa, eax

    mov edx, OFFSET promptCredits
    call WriteString
    call ReadInt
    mov credits, eax

    cmp eax, 1
    jl InvalidCredits

    cmp eax, 30
    jg InvalidCredits

    cmp gpa, 2
    jl CannotRegister

    mov edx, OFFSET canRegister
    call WriteString
    jmp Done

InvalidCredits:
    mov edx, OFFSET errorMsg
    call WriteString
    jmp Done

CannotRegister:
    mov edx, OFFSET cannotRegister
    call WriteString

Done:
    call Crlf
    exit
main ENDP
END main
```

## 5. Boolean Calculator (1)

### 문제

Create a program that functions as a simple Boolean calculator for 32-bit integers. It should display a menu that asks the user to make a selection from the following list:

1. x AND y
2. x OR y
3. NOT x
4. x XOR y
5. Exit program

When the user makes a choice, call a procedure that displays the name of the operation about to be performed. You must implement this procedure using the Table-Driven Selection technique.

### 정답

```asm
INCLUDE Irvine32.inc

.data
menu BYTE "1. AND", 0dh, 0ah,
          "2. OR", 0dh, 0ah,
          "3. NOT", 0dh, 0ah,
          "4. XOR", 0dh, 0ah,
          "5. Exit", 0dh, 0ah,
          "Select: ", 0

operationNames DWORD OFFSET andName,
                   OFFSET orName,
                   OFFSET notName,
                   OFFSET xorName

andName BYTE "AND operation", 0
orName BYTE "OR operation", 0
notName BYTE "NOT operation", 0
xorName BYTE "XOR operation", 0

.code
main PROC

MenuLoop:
    mov edx, OFFSET menu
    call WriteString
    call ReadInt

    cmp eax, 5
    je ExitProgram

    cmp eax, 1
    jl MenuLoop

    cmp eax, 4
    jg MenuLoop

    dec eax
    call DisplayOperation

    jmp MenuLoop

ExitProgram:
    exit
main ENDP

DisplayOperation PROC
    push ebx

    mov ebx, OFFSET operationNames
    mov edx, [ebx + eax * 4]
    call WriteString
    call Crlf

    pop ebx
    ret
DisplayOperation ENDP

END main
```

## 6. Boolean Calculator (2)

### 문제

Continue the solution program from Exercise 5 by implementing the following procedures:

- AND_op: Prompt the user for two hexadecimal integers. AND them together and display the result in hexadecimal.
- OR_op: Prompt the user for two hexadecimal integers. OR them together and display the result in hexadecimal.
- NOT_op: Prompt the user for a hexadecimal integer. NOT the integer and display the result in hexadecimal.
- XOR_op: Prompt the user for two hexadecimal integers. Exclusive-OR them together and display the result in hexadecimal.

### 정답

```asm
INCLUDE Irvine32.inc

.data
menu BYTE "1. AND", 0dh, 0ah,
          "2. OR", 0dh, 0ah,
          "3. NOT", 0dh, 0ah,
          "4. XOR", 0dh, 0ah,
          "5. Exit", 0dh, 0ah,
          "Select: ", 0

promptX BYTE "Enter hexadecimal x: ", 0
promptY BYTE "Enter hexadecimal y: ", 0

.code
main PROC

MenuLoop:
    mov edx, OFFSET menu
    call WriteString
    call ReadInt

    cmp eax, 5
    je ExitProgram

    cmp eax, 1
    je AND_op

    cmp eax, 2
    je OR_op

    cmp eax, 3
    je NOT_op

    cmp eax, 4
    je XOR_op

    jmp MenuLoop

AND_op:
    call ReadTwoHex
    and eax, ebx
    call WriteHex
    call Crlf
    jmp MenuLoop

OR_op:
    call ReadTwoHex
    or eax, ebx
    call WriteHex
    call Crlf
    jmp MenuLoop

NOT_op:
    mov edx, OFFSET promptX
    call WriteString
    call ReadHex

    not eax
    call WriteHex
    call Crlf
    jmp MenuLoop

XOR_op:
    call ReadTwoHex
    xor eax, ebx
    call WriteHex
    call Crlf
    jmp MenuLoop

ExitProgram:
    exit
main ENDP

ReadTwoHex PROC
    push ecx
    push edx

    mov edx, OFFSET promptX
    call WriteString
    call ReadHex
    push eax

    mov edx, OFFSET promptY
    call WriteString
    call ReadHex
    mov ebx, eax

    pop eax

    pop edx
    pop ecx
    ret
ReadTwoHex ENDP

END main
```

## 7. Probabilities and Colors

### 문제

Write a program that randomly chooses among three different colors for displaying text on the screen. Use a loop to display 20 lines of text, each with a randomly chosen color.

The probabilities for each color are as follows:

- White = 30%
- Blue = 10%
- Green = 60%

Generate a random integer between 0 and 9. If the resulting integer falls in the range 0 to 2, choose white. If the integer equals 3, choose blue. If the integer falls in the range 4 to 9, choose green.

### 정답

```asm
INCLUDE Irvine32.inc

.data
message BYTE "Random color text", 0

.code
main PROC
    call Randomize
    mov ecx, 20

L1:
    mov eax, 10
    call RandomRange

    cmp eax, 3
    jl White

    cmp eax, 3
    je Blue

    jmp Green

White:
    mov eax, 15
    call SetTextColor
    jmp Display

Blue:
    mov eax, 9
    call SetTextColor
    jmp Display

Green:
    mov eax, 2
    call SetTextColor

Display:
    mov edx, OFFSET message
    call WriteString
    call Crlf

    loop L1

    mov eax, 7
    call SetTextColor

    exit
main ENDP
END main
```

## 8. Message Encryption

### 문제

Revise the encryption program in Section 6.3.4 in the following manner: Create an encryption key consisting of multiple characters. Use this key to encrypt and decrypt the plaintext by XORing each character of the key against a corresponding byte in the message. Repeat the key as many times as necessary until all plain text bytes are translated.

Suppose the key were equal to "ABXmv#7".

### 정답

```asm
INCLUDE Irvine32.inc

.data
message BYTE "This is a plaintext message", 0
key BYTE "ABXmv#7"
keyLength = LENGTHOF key

.code
main PROC
    mov esi, OFFSET message
    mov edi, OFFSET key
    mov ecx, LENGTHOF message - 1
    call EncryptMessage

    mov esi, OFFSET message
    mov edi, OFFSET key
    mov ecx, LENGTHOF message - 1
    call EncryptMessage

    mov edx, OFFSET message
    call WriteString
    call Crlf

    exit
main ENDP

EncryptMessage PROC
    push eax
    push ebx
    push edx

    mov ebx, 0

L1:
    mov al, [esi]
    xor al, [edi + ebx]
    mov [esi], al

    inc esi
    inc ebx

    cmp ebx, keyLength
    jb SkipReset

    mov ebx, 0

SkipReset:
    loop L1

    pop edx
    pop ebx
    pop eax

    ret
EncryptMessage ENDP

END main
```

## 9. Validating a PIN

### 문제

Create a procedure named Validate_PIN that receives a pointer to an array of byte containing a 5-digit PIN. Declare two arrays to hold the minimum and maximum range values, and use these arrays to validate each digit of the PIN.

If any digit is found to be outside its valid range, immediately return the digit's position (between 1 and 5) in the EAX register. If the entire PIN is valid, return 0 in EAX.

The acceptable ranges are:

| Digit Number | Range |
|---|---|
| 1 | 5 to 9 |
| 2 | 2 to 5 |
| 3 | 4 to 8 |
| 4 | 1 to 4 |
| 5 | 3 to 6 |

### 정답

```asm
INCLUDE Irvine32.inc

.data
minRange BYTE 5, 2, 4, 1, 3
maxRange BYTE 9, 5, 8, 4, 6

pin1 BYTE 5, 2, 4, 1, 3
pin2 BYTE 4, 3, 5, 2, 4
pin3 BYTE 5, 2, 4, 1, 7
pin4 BYTE 9, 5, 8, 4, 6

.code
main PROC
    mov esi, OFFSET pin1
    call Validate_PIN
    call WriteDec
    call Crlf

    mov esi, OFFSET pin2
    call Validate_PIN
    call WriteDec
    call Crlf

    mov esi, OFFSET pin3
    call Validate_PIN
    call WriteDec
    call Crlf

    mov esi, OFFSET pin4
    call Validate_PIN
    call WriteDec
    call Crlf

    exit
main ENDP

Validate_PIN PROC
    push ebx
    push ecx
    push edx
    push edi

    mov edi, 0
    mov ecx, 5

L1:
    mov al, [esi + edi]

    cmp al, minRange[edi]
    jb InvalidPIN

    cmp al, maxRange[edi]
    ja InvalidPIN

    inc edi
    loop L1

    mov eax, 0
    jmp Done

InvalidPIN:
    mov eax, edi
    inc eax

Done:
    pop edi
    pop edx
    pop ecx
    pop ebx

    ret
Validate_PIN ENDP

END main
```

## 10. Parity Checking

### 문제

Create a procedure that returns True in the EAX register if the bytes in an array contain even parity, or False if the parity is odd. In other words, if you count all the bits in the entire array, their count will be even or odd.

Preserve all other register values between calls to the procedure.

For test data, create two arrays containing at least 10 bytes, one having even parity, and another having odd parity.

### 정답

```asm
INCLUDE Irvine32.inc

.data
evenArray BYTE 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
oddArray BYTE 1, 2, 3, 4, 5, 6, 7, 8, 9, 11

.code
main PROC
    mov esi, OFFSET evenArray
    mov ecx, LENGTHOF evenArray
    call ParityCheck
    call WriteDec
    call Crlf

    mov esi, OFFSET oddArray
    mov ecx, LENGTHOF oddArray
    call ParityCheck
    call WriteDec
    call Crlf

    exit
main ENDP

ParityCheck PROC
    push ebx
    push ecx
    push esi
    push edi
    push edx

    mov bl, 0

    jecxz EmptyArray

L1:
    xor bl, [esi]

    inc esi
    loop L1

    mov al, bl
    setpe al
    movzx eax, al

    jmp Done

EmptyArray:
    mov eax, 1

Done:
    pop edx
    pop edi
    pop esi
    pop ecx
    pop ebx

    ret
ParityCheck ENDP

END main
```
