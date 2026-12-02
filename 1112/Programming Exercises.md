# 9.10 Programming Exercises

## 1. Improved Str_copy Procedure

### 문제

Create a procedure named **Str_copyN** that copies a null-terminated source string to a target string, receiving an additional input parameter specifying the maximum number of characters to copy. Write a driver program to test the procedure.

### 정답

```asm
INCLUDE Irvine32.inc

Str_copyN PROTO,
    source:PTR BYTE,
    target:PTR BYTE,
    maxChars:DWORD

.data
srcStr BYTE "Assembly Language Programming", 0
dstStr BYTE 50 DUP(0)

.code
main PROC
    INVOKE Str_copyN, ADDR srcStr, ADDR dstStr, 8
    mov edx, OFFSET dstStr
    call WriteString
    call Crlf
    exit
main ENDP

Str_copyN PROC USES eax ecx esi edi,
    source:PTR BYTE,
    target:PTR BYTE,
    maxChars:DWORD

    mov esi, source
    mov edi, target
    mov ecx, maxChars
    cmp ecx, 0
    jle Done

L1:
    mov al, [esi]
    mov [edi], al
    cmp al, 0
    je Finish
    inc esi
    inc edi
    loop L1

Done:
    mov BYTE PTR [edi], 0

Finish:
    ret
Str_copyN ENDP

END main
```

## 2. Str_concat Procedure

### 문제

Write a procedure named **Str_concat** that appends a source string to the end of a target string, assuming the target buffer has enough space. Pass pointers to both strings and write a test program.

### 정답

```asm
INCLUDE Irvine32.inc

Str_concat PROTO,
    target:PTR BYTE,
    source:PTR BYTE

.data
targetStr BYTE "ABCDE", 10 DUP(0)
sourceStr BYTE "FGH", 0

.code
main PROC
    INVOKE Str_concat, ADDR targetStr, ADDR sourceStr
    mov edx, OFFSET targetStr
    call WriteString
    call Crlf
    exit
main ENDP

Str_concat PROC USES eax esi edi,
    target:PTR BYTE,
    source:PTR BYTE

    mov edi, target
FindEnd:
    cmp BYTE PTR [edi], 0
    je CopyLoop
    inc edi
    jmp FindEnd

CopyLoop:
    mov esi, source
L1:
    mov al, [esi]
    mov [edi], al
    cmp al, 0
    je Done
    inc esi
    inc edi
    jmp L1

Done:
    ret
Str_concat ENDP

END main
```

## 3. Str_remove Procedure

### 문제

Write a procedure named **Str_remove** that deletes $n$ characters from a string starting at a given position pointer. Pass a pointer to the removal position and an integer count of characters to delete, then test it.

### 정답

```asm
INCLUDE Irvine32.inc

Str_remove PROTO,
    pStart:PTR BYTE,
    nChars:DWORD

.data
target BYTE "abcxxxxdefghijklmop", 0

.code
main PROC
    INVOKE Str_remove, ADDR [target + 3], 4
    mov edx, OFFSET target
    call WriteString
    call Crlf
    exit
main ENDP

Str_remove PROC USES eax ecx esi edi,
    pStart:PTR BYTE,
    nChars:DWORD

    mov edi, pStart
    mov esi, pStart
    mov ecx, nChars

AdvanceSrc:
    cmp ecx, 0
    je ShiftLoop
    cmp BYTE PTR [esi], 0
    je Terminate
    inc esi
    dec ecx
    jmp AdvanceSrc

ShiftLoop:
    mov al, [esi]
    mov [edi], al
    cmp al, 0
    je Done
    inc esi
    inc edi
    jmp ShiftLoop

Terminate:
    mov BYTE PTR [edi], 0

Done:
    ret
Str_remove ENDP

END main
```

## 4. Str_find Procedure

### 문제

Write a procedure named **Str_find** that locates the first occurrence of a source substring within a target string. If found, set the Zero flag ($ZF = 1$) and return the matching offset in EAX; otherwise clear the Zero flag ($ZF = 0$).

### 정답

```asm
INCLUDE Irvine32.inc

Str_find PROTO,
    pSource:PTR BYTE,
    pTarget:PTR BYTE

.data
target BYTE "123ABC342432", 0
source BYTE "ABC", 0
pos    DWORD ?
msgFound BYTE "Found at offset: ", 0
msgNotFound BYTE "Not found", 0

.code
main PROC
    INVOKE Str_find, ADDR source, ADDR target
    jnz NotFound
    mov pos, eax
    mov edx, OFFSET msgFound
    call WriteString
    mov eax, pos
    call WriteHex
    call Crlf
    jmp Quit

NotFound:
    mov edx, OFFSET msgNotFound
    call WriteString
    call Crlf

Quit:
    exit
main ENDP

Str_find PROC USES ebx ecx edx esi edi,
    pSource:PTR BYTE,
    pTarget:PTR BYTE

    mov edi, pTarget
OuterLoop:
    cmp BYTE PTR [edi], 0
    je NotMatched

    mov esi, pSource
    mov ebx, edi

InnerLoop:
    mov al, [esi]
    cmp al, 0
    je Matched
    mov dl, [ebx]
    cmp dl, 0
    je NotMatched
    cmp al, dl
    jne NextTargetChar
    inc esi
    inc ebx
    jmp InnerLoop

NextTargetChar:
    inc edi
    jmp OuterLoop

Matched:
    mov eax, edi
    cmp eax, eax
    ret

NotMatched:
    or eax, 1
    ret
Str_find ENDP

END main
```

## 5. Str_nextWord Procedure

### 문제

Write a procedure named **Str_nextWord** that searches a string for a specified delimiter character and replaces it with a null byte. If found, set the Zero flag ($ZF = 1$) and return the address of the character immediately following the delimiter in EAX; otherwise clear the Zero flag ($ZF = 0$).

### 정답

```asm
INCLUDE Irvine32.inc

Str_nextWord PROTO,
    pString:PTR BYTE,
    delimiter:BYTE

.data
target BYTE "Johnson,Calvin", 0

.code
main PROC
    INVOKE Str_nextWord, ADDR target, ','
    jnz NotFound
    mov edx, eax
    call WriteString
    call Crlf
    mov edx, OFFSET target
    call WriteString
    call Crlf
NotFound:
    exit
main ENDP

Str_nextWord PROC USES edi,
    pString:PTR BYTE,
    delimiter:BYTE

    mov edi, pString
    mov al, delimiter

ScanLoop:
    cmp BYTE PTR [edi], 0
    je NotFound
    cmp [edi], al
    je Found
    inc edi
    jmp ScanLoop

Found:
    mov BYTE PTR [edi], 0
    inc edi
    mov eax, edi
    cmp eax, eax
    ret

NotFound:
    or eax, 1
    ret
Str_nextWord ENDP

END main
```

## 6. Constructing a Frequency Table

### 문제

Write a procedure named **Get_frequencies** that takes a pointer to a null-terminated string and a pointer to a 256-element DWORD array initialized to zeros, and counts how many times each ASCII character appears in the string.

### 정답

```asm
INCLUDE Irvine32.inc

Get_frequencies PROTO,
    pString:PTR BYTE,
    pTable:PTR DWORD

.data
target BYTE "AAEBDCFBBC", 0
freqTable DWORD 256 DUP(0)

.code
main PROC
    INVOKE Get_frequencies, ADDR target, ADDR freqTable

    mov ecx, 11
    mov esi, 41h
PrintLoop:
    mov eax, esi
    call WriteHex
    mov al, ':'
    call WriteChar
    mov eax, freqTable[esi * 4]
    call WriteDec
    call Crlf
    inc esi
    loop PrintLoop

    exit
main ENDP

Get_frequencies PROC USES eax esi edi,
    pString:PTR BYTE,
    pTable:PTR DWORD

    mov esi, pString
    mov edi, pTable

L1:
    movzx eax, BYTE PTR [esi]
    cmp al, 0
    je Done
    inc DWORD PTR [edi + eax * 4]
    inc esi
    jmp L1

Done:
    ret
Get_frequencies ENDP

END main
```

## 7. Sieve of Eratosthenes

### 문제

Implement the Sieve of Eratosthenes algorithm using a 65,000-byte array in an uninitialized data segment (`.data?`). Initialize the array with `STOSB`, mark multiples of prime numbers starting from 2, and display all prime numbers between 2 and 65,000.

### 정답

```asm
INCLUDE Irvine32.inc

MAX_NUM = 65000

.data?
sieve BYTE MAX_NUM DUP(?)

.code
main PROC
    cld
    mov edi, OFFSET sieve
    mov ecx, MAX_NUM
    mov al, 0
    rep stosb

    mov esi, 2
OuterLoop:
    mov eax, esi
    mul esi
    cmp eax, MAX_NUM
    jae PrintPrimes

    cmp sieve[esi], 0
    jne NextPrime

    mov edi, eax
MarkLoop:
    cmp edi, MAX_NUM
    jae NextPrime
    mov sieve[edi], 1
    add edi, esi
    jmp MarkLoop

NextPrime:
    inc esi
    jmp OuterLoop

PrintPrimes:
    mov esi, 2
DisplayLoop:
    cmp esi, MAX_NUM
    jae Done
    cmp sieve[esi], 0
    jne SkipPrint
    mov eax, esi
    call WriteDec
    mov al, ' '
    call WriteChar
SkipPrint:
    inc esi
    jmp DisplayLoop

Done:
    call Crlf
    exit
main ENDP

END main
```

## 8. Bubble Sort

### 문제

Modify the **BubbleSort** procedure by adding an exchange flag variable that is set to 1 whenever a pair of elements is swapped in the inner loop. Exit the sorting procedure early if a complete pass finishes with no exchanges.

### 정답

```asm
INCLUDE Irvine32.inc

BubbleSort PROTO,
    pArray:PTR DWORD,
    count:DWORD

.data
array DWORD 5, 1, 4, 2, 8, 9, 10

.code
main PROC
    INVOKE BubbleSort, ADDR array, LENGTHOF array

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

BubbleSort PROC USES eax ebx ecx esi,
    pArray:PTR DWORD,
    count:DWORD
    LOCAL exchangeFlag:DWORD

    mov ecx, count
    dec ecx
    jle Done

L1:
    push ecx
    mov esi, pArray
    mov exchangeFlag, 0

L2:
    mov eax, [esi]
    cmp [esi + 4], eax
    jge L3
    xchg eax, [esi + 4]
    mov [esi], eax
    mov exchangeFlag, 1

L3:
    add esi, 4
    loop L2

    pop ecx
    cmp exchangeFlag, 0
    je Done
    loop L1

Done:
    ret
BubbleSort ENDP

END main
```

## 9. Binary Search

### 문제

Rewrite the **BinarySearch** procedure using CPU registers instead of local variables for `mid`, `first`, and `last`, and include comments documenting the role of each register.

### 정답

```asm
INCLUDE Irvine32.inc

BinarySearch PROTO,
    pArray:PTR DWORD,
    count:DWORD,
    searchVal:DWORD

.data
array DWORD 2, 5, 8, 12, 16, 23, 38, 56, 72, 91

.code
main PROC
    INVOKE BinarySearch, ADDR array, LENGTHOF array, 23
    call WriteInt
    call Crlf
    exit
main ENDP

BinarySearch PROC USES ebx ecx edx esi edi,
    pArray:PTR DWORD,
    count:DWORD,
    searchVal:DWORD

    ; EBX = first (lower bound index)
    ; EDX = last (upper bound index)
    ; EAX = mid (midpoint index)
    ; EDI = searchVal (target value)
    ; ESI = pArray (base address of array)

    mov ebx, 0
    mov edx, count
    dec edx
    mov edi, searchVal
    mov esi, pArray

L1:
    cmp ebx, edx
    jg NotFound

    mov eax, edx
    add eax, ebx
    shr eax, 1

    mov ecx, [esi + eax * 4]
    cmp ecx, edi
    jl IsLess
    jg IsGreater
    jmp Done

IsLess:
    mov ebx, eax
    inc ebx
    jmp L1

IsGreater:
    mov edx, eax
    dec edx
    jmp L1

NotFound:
    mov eax, -1

Done:
    ret
BinarySearch ENDP

END main
```

## 10. Letter Matrix

### 문제

Create a procedure that generates and displays a $4 \times 4$ matrix of random uppercase letters where each cell has a $50\%$ probability of being a vowel (`A`, `E`, `I`, `O`, `U`) and a $50\%$ probability of being a consonant. Call the procedure five times in a loop.

### 정답

```asm
INCLUDE Irvine32.inc

.data
vowels BYTE "AEIOU"
consonants BYTE "BCDFGHJKLMNPQRSTVWXYZ"

.code
main PROC
    call Randomize
    mov ecx, 5
L1:
    call GenerateMatrix
    call Crlf
    loop L1
    exit
main ENDP

GenerateMatrix PROC USES eax ebx ecx edx
    mov ecx, 4
RowLoop:
    push ecx
    mov ecx, 4
ColLoop:
    mov eax, 2
    call RandomRange
    cmp eax, 0
    je PickVowel

    mov eax, LENGTHOF consonants
    call RandomRange
    mov al, consonants[eax]
    jmp PrintChar

PickVowel:
    mov eax, LENGTHOF vowels
    call RandomRange
    mov al, vowels[eax]

PrintChar:
    call WriteChar
    mov al, ' '
    call WriteChar
    loop ColLoop

    call Crlf
    pop ecx
    loop RowLoop
    ret
GenerateMatrix ENDP

END main
```

## 11. Letter Matrix/Sets with Vowels

### 문제

Generate a single random $4 \times 4$ letter matrix ($50\%$ vowel probability per letter), extract all 4-letter sets along every row, column, and both main diagonals, and display only those sets that contain exactly two vowels.

### 정답

```asm
INCLUDE Irvine32.inc

.data
vowels BYTE "AEIOU"
consonants BYTE "BCDFGHJKLMNPQRSTVWXYZ"
matrix BYTE 16 DUP(?)
setBuf BYTE 5 DUP(0)

.code
main PROC
    call Randomize
    call FillMatrix
    call DisplayMatrix
    call Crlf
    call CheckSets
    exit
main ENDP

FillMatrix PROC USES eax ecx edi
    mov edi, OFFSET matrix
    mov ecx, 16
L1:
    mov eax, 2
    call RandomRange
    cmp eax, 0
    je GetVowel

    mov eax, LENGTHOF consonants
    call RandomRange
    mov al, consonants[eax]
    jmp StoreChar

GetVowel:
    mov eax, LENGTHOF vowels
    call RandomRange
    mov al, vowels[eax]

StoreChar:
    mov [edi], al
    inc edi
    loop L1
    ret
FillMatrix ENDP

DisplayMatrix PROC USES eax ecx esi
    mov esi, OFFSET matrix
    mov ecx, 4
R1:
    push ecx
    mov ecx, 4
C1:
    mov al, [esi]
    call WriteChar
    mov al, ' '
    call WriteChar
    inc esi
    loop C1
    call Crlf
    pop ecx
    loop R1
    ret
DisplayMatrix ENDP

CheckSets PROC USES eax ebx ecx esi
    ; Check 4 rows
    mov ebx, 0
RowSets:
    cmp ebx, 4
    jae ColSetsStart
    mov esi, ebx
    shl esi, 2
    mov ecx, 0
CopyRow:
    mov al, matrix[esi + ecx]
    mov setBuf[ecx], al
    inc ecx
    cmp ecx, 4
    jb CopyRow
    call PrintIfTwoVowels
    inc ebx
    jmp RowSets

ColSetsStart:
    ; Check 4 columns
    mov ebx, 0
ColSets:
    cmp ebx, 4
    jae DiagSets
    mov ecx, 0
    mov esi, ebx
CopyCol:
    mov al, matrix[esi]
    mov setBuf[ecx], al
    add esi, 4
    inc ecx
    cmp ecx, 4
    jb CopyCol
    call PrintIfTwoVowels
    inc ebx
    jmp ColSets

DiagSets:
    ; Main diagonal (0, 5, 10, 15)
    mov al, matrix[0]
    mov setBuf[0], al
    mov al, matrix[5]
    mov setBuf[1], al
    mov al, matrix[10]
    mov setBuf[2], al
    mov al, matrix[15]
    mov setBuf[3], al
    call PrintIfTwoVowels

    ; Anti-diagonal (3, 6, 9, 12)
    mov al, matrix[3]
    mov setBuf[0], al
    mov al, matrix[6]
    mov setBuf[1], al
    mov al, matrix[9]
    mov setBuf[2], al
    mov al, matrix[12]
    mov setBuf[3], al
    call PrintIfTwoVowels

    ret
CheckSets ENDP

PrintIfTwoVowels PROC USES eax ecx edx
    mov ecx, 0
    mov edx, 0
CheckLoop:
    mov al, setBuf[ecx]
    cmp al, 'A'
    je IncVowel
    cmp al, 'E'
    je IncVowel
    cmp al, 'I'
    je IncVowel
    cmp al, 'O'
    je IncVowel
    cmp al, 'U'
    je IncVowel
    jmp NextChar
IncVowel:
    inc edx
NextChar:
    inc ecx
    cmp ecx, 4
    jb CheckLoop

    cmp edx, 2
    jne Done
    mov edx, OFFSET setBuf
    call WriteString
    mov al, ' '
    call WriteChar
Done:
    ret
PrintIfTwoVowels ENDP

END main
```

## 12. Calculating the Sum of an Array Row

### 문제

Write a procedure named **calc_row_sum** using explicit stack parameters (`[ebp+8]`, etc., without `INVOKE` or `PROC` parameter lists) that receives `array offset`, `row size`, `array type`, and `row index`, and returns the sum of the selected row in EAX. Test with `BYTE`, `WORD`, and `DWORD` two-dimensional arrays.

### 정답

```asm
INCLUDE Irvine32.inc

.data
byteArr  BYTE  1, 2, 3, 4
         BYTE  5, 6, 7, 8
         BYTE  9, 10, 11, 12

wordArr  WORD  10, 20, 30
         WORD  40, 50, 60

dwordArr DWORD 100, 200, 300
         DWORD 400, 500, 600

prompt BYTE "Enter row index: ", 0

.code
main PROC
    mov edx, OFFSET prompt
    call WriteString
    call ReadInt

    ; Test BYTE array (row 1 by user or EAX)
    push eax
    push TYPE byteArr
    push 4
    push OFFSET byteArr
    call calc_row_sum
    call WriteInt
    call Crlf

    ; Test WORD array (row 1)
    push 1
    push TYPE wordArr
    push 3
    push OFFSET wordArr
    call calc_row_sum
    call WriteInt
    call Crlf

    ; Test DWORD array (row 0)
    push 0
    push TYPE dwordArr
    push 3
    push OFFSET dwordArr
    call calc_row_sum
    call WriteInt
    call Crlf

    exit
main ENDP

calc_row_sum PROC
    push ebp
    mov ebp, esp
    push ebx
    push ecx
    push edx
    push esi

    ; [ebp + 8]  = array offset
    ; [ebp + 12] = row size (elements per row)
    ; [ebp + 16] = array type (1, 2, or 4)
    ; [ebp + 20] = row index

    mov esi, [ebp + 8]
    mov eax, [ebp + 20]
    mul DWORD PTR [ebp + 12]
    mul DWORD PTR [ebp + 16]
    add esi, eax

    mov ecx, [ebp + 12]
    mov ebx, [ebp + 16]
    mov eax, 0

SumLoop:
    cmp ebx, 1
    je AddByte
    cmp ebx, 2
    je AddWord

    add eax, [esi]
    add esi, 4
    jmp NextElem

AddByte:
    movzx edx, BYTE PTR [esi]
    add eax, edx
    inc esi
    jmp NextElem

AddWord:
    movzx edx, WORD PTR [esi]
    add eax, edx
    add esi, 2

NextElem:
    loop SumLoop

    pop esi
    pop edx
    pop ecx
    pop ebx
    pop ebp
    ret 16
calc_row_sum ENDP

END main
```

## 13. Trimming Leading Characters

### 문제

Create a variant of `Str_trim` named **Str_trimLeading** that removes all leading occurrences of a specified character from the start of a null-terminated string and shifts the remaining characters left.

### 정답

```asm
INCLUDE Irvine32.inc

Str_trimLeading PROTO,
    pString:PTR BYTE,
    charToTrim:BYTE

.data
testStr BYTE "###ABC", 0

.code
main PROC
    INVOKE Str_trimLeading, ADDR testStr, '#'
    mov edx, OFFSET testStr
    call WriteString
    call Crlf
    exit
main ENDP

Str_trimLeading PROC USES eax esi edi,
    pString:PTR BYTE,
    charToTrim:BYTE

    mov esi, pString
    mov edi, pString
    mov al, charToTrim

SkipLeading:
    cmp BYTE PTR [esi], 0
    je Terminate
    cmp [esi], al
    jne ShiftLeft
    inc esi
    jmp SkipLeading

ShiftLeft:
    mov al, [esi]
    mov [edi], al
    cmp al, 0
    je Done
    inc esi
    inc edi
    jmp ShiftLeft

Terminate:
    mov BYTE PTR [edi], 0

Done:
    ret
Str_trimLeading ENDP

END main
```

## 14. Trimming a Set of Characters

### 문제

Create a variant of `Str_trim` named **Str_trimSet** that removes all trailing characters from the end of a string that match any character contained in a specified null-terminated filter string.

### 정답

```asm
INCLUDE Irvine32.inc

Str_trimSet PROTO,
    pString:PTR BYTE,
    pFilter:PTR BYTE

.data
targetStr BYTE "ABC#$&", 0
filterSet BYTE "%#!;$&*", 0

.code
main PROC
    INVOKE Str_trimSet, ADDR targetStr, ADDR filterSet
    mov edx, OFFSET targetStr
    call WriteString
    call Crlf
    exit
main ENDP

Str_trimSet PROC USES eax ebx esi edi,
    pString:PTR BYTE,
    pFilter:PTR BYTE

    mov edi, pString
    cmp BYTE PTR [edi], 0
    je Done

FindEnd:
    cmp BYTE PTR [edi], 0
    je BackOne
    inc edi
    jmp FindEnd

BackOne:
    dec edi

TrimLoop:
    cmp edi, pString
    jb Done
    mov al, [edi]
    mov esi, pFilter

CheckFilter:
    mov bl, [esi]
    cmp bl, 0
    je Done
    cmp al, bl
    je RemoveChar
    inc esi
    jmp CheckFilter

RemoveChar:
    mov BYTE PTR [edi], 0
    dec edi
    jmp TrimLoop

Done:
    ret
Str_trimSet ENDP

END main
```
