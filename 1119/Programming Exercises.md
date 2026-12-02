# 10.8 Programming Exercises

## 1. mReadkey Macro

### 문제

Create a macro that waits for a keystroke and returns the key that was pressed. The macro should include parameters for the ASCII code and keyboard scan code. *Hint:* Call ReadChar from the book's link library. Write a program that tests your macro. For example, the following code waits for a key; when it returns, the two arguments contain the ASCII code and scan code:

```asm
.data
ascii BYTE ?
scan BYTE ?
.code
mReadkey ascii, scan
```

### 정답

```asm
INCLUDE Irvine32.inc

mReadkey MACRO asciiCode, scanCode
    push eax
    call ReadChar
    mov asciiCode, al
    mov scanCode, ah
    pop eax
ENDM

.data
ascii BYTE ?
scan  BYTE ?
msgAscii BYTE "ASCII code (hex): ", 0
msgScan  BYTE "Scan code (hex): ", 0

.code
main PROC
    mReadkey ascii, scan

    mov edx, OFFSET msgAscii
    call WriteString
    movzx eax, ascii
    call WriteHex
    call Crlf

    mov edx, OFFSET msgScan
    call WriteString
    movzx eax, scan
    call WriteHex
    call Crlf

    exit
main ENDP

END main
```

## 2. mWritestringAttr Macro

### 문제

(Requires reading ahead to Section 11.1.11.) Create a macro that writes a null-terminated string to the console with a given text color. The macro parameters should include the string name and the color. *Hint:* Call SetTextColor from the book's link library. Write a program that tests your macro with several strings in different colors. Sample call:

```asm
.data
myString db "Here is my string",0
.code
mWritestring myString, white
```

### 정답

```asm
INCLUDE Irvine32.inc

mWritestringAttr MACRO stringName, textColor
    push eax
    push edx
    call GetTextColor
    push eax

    mov eax, textColor
    call SetTextColor
    mov edx, OFFSET stringName
    call WriteString

    pop eax
    call SetTextColor
    pop edx
    pop eax
ENDM

.data
str1 BYTE "First string in white", 0
str2 BYTE "Second string in yellow", 0
str3 BYTE "Third string in lightCyan", 0

.code
main PROC
    mWritestringAttr str1, white
    call Crlf
    mWritestringAttr str2, yellow
    call Crlf
    mWritestringAttr str3, lightCyan
    call Crlf
    exit
main ENDP

END main
```

## 3. mMove32 Macro

### 문제

Write a macro named **mMove32** that receives two 32-bit memory operands. The macro should move the source operand to the destination operand. Write a program that tests your macro.

### 정답

```asm
INCLUDE Irvine32.inc

mMove32 MACRO destination, source
    push eax
    mov eax, source
    mov destination, eax
    pop eax
ENDM

.data
val1 DWORD 12345678h
val2 DWORD ?

.code
main PROC
    mMove32 val2, val1
    mov eax, val2
    call WriteHex
    call Crlf
    exit
main ENDP

END main
```

## 4. mMult32 Macro

### 문제

Create a macro named **mMult32** that multiplies two 32-bit memory operands and produces a 32-bit product. Write a program that tests your macro.

### 정답

```asm
INCLUDE Irvine32.inc

mMult32 MACRO product, op1, op2
    push eax
    push edx
    mov eax, op1
    mul op2
    mov product, eax
    pop edx
    pop eax
ENDM

.data
num1   DWORD 125
num2   DWORD 40
result DWORD ?

.code
main PROC
    mMult32 result, num1, num2
    mov eax, result
    call WriteDec
    call Crlf
    exit
main ENDP

END main
```

## 5. mReadInt Macro

### 문제

Create a macro named **mReadInt** that reads a 16- or 32-bit signed integer from standard input and returns the value in an argument. Use conditional operators to allow the macro to adapt to the size of the desired result. Write a program that tests the macro, passing it operands of various sizes.

### 정답

```asm
INCLUDE Irvine32.inc

mReadInt MACRO intVal
    push eax
    call ReadInt
    IF TYPE intVal EQ 2
        mov intVal, ax
    ELSEIF TYPE intVal EQ 4
        mov intVal, eax
    ELSE
        ECHO Error: Operand must be 16-bit or 32-bit
    ENDIF
    pop eax
ENDM

.data
val16 SWORD ?
val32 SDWORD ?

.code
main PROC
    mReadInt val16
    movsx eax, val16
    call WriteInt
    call Crlf

    mReadInt val32
    mov eax, val32
    call WriteInt
    call Crlf

    exit
main ENDP

END main
```

## 6. mWriteInt Macro

### 문제

Create a macro named **mWriteInt** that writes a signed integer to standard output by calling the **WriteInt** library procedure. The argument passed to the macro can be a byte, word, or doubleword. Use conditional operators in the macro so it adapts to the size of the argument. Write a program that tests the macro, passing it arguments of different sizes.

### 정답

```asm
INCLUDE Irvine32.inc

mWriteInt MACRO intVal
    push eax
    IF TYPE intVal EQ 1
        movsx eax, intVal
    ELSEIF TYPE intVal EQ 2
        movsx eax, intVal
    ELSEIF TYPE intVal EQ 4
        mov eax, intVal
    ELSE
        ECHO Error: Operand must be 8, 16, or 32 bits
    ENDIF
    call WriteInt
    pop eax
ENDM

.data
bVal SBYTE -42
wVal SWORD -1234
dVal SDWORD 987654

.code
main PROC
    mWriteInt bVal
    call Crlf
    mWriteInt wVal
    call Crlf
    mWriteInt dVal
    call Crlf
    exit
main ENDP

END main
```

## 7. The Professor's Lost Phone

### 문제

When the professor took the drunkard's walk around campus in Section 10.1.6, we discovered that he lost his cell phone somewhere along the path. When you simulate the drunken walk, your program must drop the phone wherever the professor is standing at some random time interval. Each time you run the program, the cell phone will be lost at a different time interval (and location).

### 정답

```asm
INCLUDE Irvine32.inc

WalkMax = 50
StartX  = 25
StartY  = 25

DrunkardWalk STRUCT
    path COORD WalkMax DUP(<0,0>)
    pathsUsed WORD 0
DrunkardWalk ENDS

DisplayPosition PROTO currX:WORD, currY:WORD

.data
aWalk DrunkardWalk <>
phoneDropStep DWORD ?
msgPhone BYTE " <-- Cell phone dropped here!", 0

.code
main PROC
    call Randomize
    mov eax, WalkMax
    call RandomRange
    mov phoneDropStep, eax

    mov esi, OFFSET aWalk
    call TakeDrunkenWalk
    exit
main ENDP

TakeDrunkenWalk PROC
    LOCAL currX:WORD, currY:WORD

    pushad
    mov edi, esi
    add edi, OFFSET DrunkardWalk.path
    mov ecx, WalkMax
    mov currX, StartX
    mov currY, StartY
    mov ebx, 0

Again:
    mov ax, currX
    mov (COORD PTR [edi]).X, ax
    mov ax, currY
    mov (COORD PTR [edi]).Y, ax

    INVOKE DisplayPosition, currX, currY
    cmp ebx, phoneDropStep
    jne SkipPhoneMsg
    mov edx, OFFSET msgPhone
    call WriteString
SkipPhoneMsg:
    call Crlf

    mov eax, 4
    call RandomRange
    .IF eax == 0
        dec currY
    .ELSEIF eax == 1
        inc currY
    .ELSEIF eax == 2
        dec currX
    .ELSE
        inc currX
    .ENDIF

    add edi, TYPE COORD
    inc ebx
    loop Again

Finish:
    mov (DrunkardWalk PTR [esi]).pathsUsed, WalkMax
    popad
    ret
TakeDrunkenWalk ENDP

DisplayPosition PROC currX:WORD, currY:WORD
.data
commaStr BYTE ",", 0
.code
    pushad
    movzx eax, currX
    call WriteDec
    mov edx, OFFSET commaStr
    call WriteString
    movzx eax, currY
    call WriteDec
    popad
    ret
DisplayPosition ENDP

END main
```

## 8. Drunkard's Walk with Probabilities

### 문제

When testing the DrunkardWalk program, you may have noticed that the professor doesn't seem to wander very far from the starting point. This is no doubt caused by an equal probability of the professor moving in any direction. Modify the program so there is a $50\%$ probability the professor will continue to walk in the same direction as he or she did when taking the previous step. There should be a $10\%$ probability that he or she will reverse direction and a $20\%$ probability that he or she will turn either right or left. Assign a default starting direction before the loop begins.

### 정답

```asm
INCLUDE Irvine32.inc

WalkMax = 50
StartX  = 25
StartY  = 25

; Directions: 0 = North, 1 = East, 2 = South, 3 = West
DrunkardWalk STRUCT
    path COORD WalkMax DUP(<0,0>)
    pathsUsed WORD 0
DrunkardWalk ENDS

DisplayPosition PROTO currX:WORD, currY:WORD

.data
aWalk DrunkardWalk <>

.code
main PROC
    call Randomize
    mov esi, OFFSET aWalk
    call TakeDrunkenWalk
    exit
main ENDP

TakeDrunkenWalk PROC
    LOCAL currX:WORD, currY:WORD, currDir:DWORD

    pushad
    mov edi, esi
    add edi, OFFSET DrunkardWalk.path
    mov ecx, WalkMax
    mov currX, StartX
    mov currY, StartY
    mov currDir, 0          ; Default starting direction: North

Again:
    mov ax, currX
    mov (COORD PTR [edi]).X, ax
    mov ax, currY
    mov (COORD PTR [edi]).Y, ax

    INVOKE DisplayPosition, currX, currY

    ; Determine next direction based on probability (0..99)
    mov eax, 100
    call RandomRange
    .IF eax < 50
        ; 50% same direction (no change)
    .ELSEIF eax < 60
        ; 10% reverse direction (+2 mod 4)
        add currDir, 2
        and currDir, 3
    .ELSEIF eax < 80
        ; 20% turn right (+1 mod 4)
        inc currDir
        and currDir, 3
    .ELSE
        ; 20% turn left (+3 mod 4)
        add currDir, 3
        and currDir, 3
    .ENDIF

    ; Move one step in currDir
    .IF currDir == 0
        dec currY
    .ELSEIF currDir == 1
        inc currX
    .ELSEIF currDir == 2
        inc currY
    .ELSE
        dec currX
    .ENDIF

    add edi, TYPE COORD
    loop Again

    mov (DrunkardWalk PTR [esi]).pathsUsed, WalkMax
    popad
    ret
TakeDrunkenWalk ENDP

DisplayPosition PROC currX:WORD, currY:WORD
.data
commaStr BYTE ",", 0
.code
    pushad
    movzx eax, currX
    call WriteDec
    mov edx, OFFSET commaStr
    call WriteString
    movzx eax, currY
    call WriteDec
    call Crlf
    popad
    ret
DisplayPosition ENDP

END main
```

## 9. Shifting Multiple Doublewords

### 문제

Create a macro that shifts an array of 32-bit integers a variable number of bits in either direction, using the SHRD and SHLD instructions. Write a test program that tests your macro by shifting the same array in both directions and displaying the resulting values. You can assume that the array is in little-endian order. Here is a sample macro declaration:

```asm
mShiftDoublewords MACRO arrayName, direction, numberOfBits

Parameters:
    arrayName       Name of the array
    direction       Right (R) or Left (L)
    numberOfBits    Number of bit positions to shift
```

### 정답

```asm
INCLUDE Irvine32.inc

mShiftDoublewords MACRO arrayName, direction, numberOfBits
    LOCAL ShiftRightLoop, ShiftLeftLoop, DoneShift
    push eax
    push ebx
    push ecx
    push esi

    mov cl, numberOfBits
    IFIDNI <direction>, <R>
        mov esi, OFFSET arrayName
        mov ebx, LENGTHOF arrayName
        dec ebx
        jle DoneShift
    ShiftRightLoop:
        mov eax, [esi + 4]
        shrd [esi], eax, cl
        add esi, 4
        dec ebx
        jnz ShiftRightLoop
        shr DWORD PTR [esi], cl
    ELSEIFIDNI <direction>, <L>
        mov ebx, LENGTHOF arrayName
        dec ebx
        jle DoneShift
        mov esi, OFFSET arrayName
        mov eax, ebx
        shl eax, 2
        add esi, eax
    ShiftLeftLoop:
        mov eax, [esi - 4]
        shld [esi], eax, cl
        sub esi, 4
        dec ebx
        jnz ShiftLeftLoop
        shl DWORD PTR [esi], cl
    ELSE
        ECHO Error: direction must be R or L
    ENDIF

DoneShift:
    pop esi
    pop ecx
    pop ebx
    pop eax
ENDM

.data
array DWORD 648B2165h, 8C943A29h, 6DFA4B86h, 91F76C04h, 8BAF9857h

.code
main PROC
    mShiftDoublewords array, R, 4
    call DisplayArray

    mShiftDoublewords array, L, 4
    call DisplayArray

    exit
main ENDP

DisplayArray PROC USES eax ecx esi
    mov esi, OFFSET array
    mov ecx, LENGTHOF array
L1:
    mov eax, [esi]
    call WriteHex
    mov al, ' '
    call WriteChar
    add esi, 4
    loop L1
    call Crlf
    ret
DisplayArray ENDP

END main
```

## 10. Three-Operand Instructions

### 문제

Some computer instruction sets permit arithmetic instructions with three operands. Such operations sometimes appear in simple virtual assemblers used to introduce students to the concept of assembly language or using intermediate language in compilers. In the following macros, assume EAX is reserved for macro operations and is not preserved. Other registers modified by the macro must be preserved. All parameters are signed memory doublewords. Write macros that simulate the following operations:

a. `add3 destination, source1, source2`
b. `sub3 destination, source1, source2` (`destination = source1 - source2`)
c. `mul3 destination, source1, source2`
d. `div3 destination, source1, source2` (`destination = source1 / source2`)

For example, the following macro calls implement the expression $x = (w + y) \times z$:

```asm
.data
temp DWORD ?
.code
add3 temp, w, y        ; temp = w + y
mul3 x, temp, z        ; x = temp * z
```

Write a program that tests your macros by implementing four arithmetic expressions, each involving multiple operations.

### 정답

```asm
INCLUDE Irvine32.inc

add3 MACRO destination, source1, source2
    mov eax, source1
    add eax, source2
    mov destination, eax
ENDM

sub3 MACRO destination, source1, source2
    mov eax, source1
    sub eax, source2
    mov destination, eax
ENDM

mul3 MACRO destination, source1, source2
    push edx
    mov eax, source1
    imul source2
    mov destination, eax
    pop edx
ENDM

div3 MACRO destination, source1, source2
    push edx
    mov eax, source1
    cdq
    idiv source2
    mov destination, eax
    pop edx
ENDM

.data
w    SDWORD 10
y    SDWORD 20
z    SDWORD 5
x    SDWORD ?
temp SDWORD ?

.code
main PROC
    ; Expression 1: x = (w + y) * z
    add3 temp, w, y
    mul3 x, temp, z
    mov eax, x
    call WriteInt
    call Crlf

    ; Expression 2: x = (y - w) * (z + w)
    sub3 temp, y, w
    add3 x, z, w
    mul3 x, temp, x
    mov eax, x
    call WriteInt
    call Crlf

    ; Expression 3: x = (w * y) / z
    mul3 temp, w, y
    div3 x, temp, z
    mov eax, x
    call WriteInt
    call Crlf

    ; Expression 4: x = ((y + z) / w) - z
    add3 temp, y, z
    div3 temp, temp, w
    sub3 x, temp, z
    mov eax, x
    call WriteInt
    call Crlf

    exit
main ENDP

END main
```
