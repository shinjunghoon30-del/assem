# 10월 15일 수업 내용

## 1. 불리언 연산과 비교 명령어
- 논리 연산 명령어
  - AND: 비트 단위 논리곱(특정 비트 클리어·마스크·집합 교집합에 활용, CF·OF는 0으로 초기화)
  - OR: 비트 단위 논리합(특정 비트 설정·집합 합집합에 활용, CF·OF는 0으로 초기화)
  - XOR: 비트 단위 배타적 논리합(비트 반전·간단한 암호화·패리티 확인에 활용, CF·OF는 0으로 초기화)
  - NOT: 비트 단위 반전(1의 보수, 플래그 변화 없음)
- 테스트 및 비교 명령어
  - TEST: 피연산자를 변경하지 않고 암묵적 AND를 수행해 상태 플래그(ZF, SF, PF 등) 갱신
  - CMP: 피연산자를 변경하지 않고 암묵적 뺄셈(목적지 - 출발지)을 수행해 플래그 갱신(무부호는 ZF/CF, 부호 있는 수는 SF/OF/ZF 등으로 대소 관계 판별)

## 2. 조건부 점프와 조건부 루프
- 조건부 점프(Jcond): 상태 플래그나 비교 결과에 따라 분기
  - 플래그 기반: JZ/JNZ, JC/JNC, JO/JNO, JS/JNS, JP/JNP
  - 동등/카운터 0: JE/JNE, JCXZ/JECXZ/JRCXZ
  - 무부호 비교: JA/JNBE, JAE/JNB, JB/JNAE, JBE/JNA
  - 부호 비교: JG/JNLE, JGE/JNL, JL/JNGE, JLE/JNG
- 조건부 루프: ECX 감소 후 0보다 크면서 추가 플래그 조건을 만족할 때 반복
  - LOOPZ / LOOPE: ECX > 0 이고 ZF = 1 일 때 반복
  - LOOPNZ / LOOPNE: ECX > 0 이고 ZF = 0 일 때 반복

## 3. 조건 구조, 테이블 분기, 조건 제어 지시어
- 조건문·루프 구현: 비교 및 점프 명령어로 IF, IF-ELSE, 중첩 IF, 논리 AND/OR 복합 조건, WHILE 루프, 배열 순차 검색, 테이블 기반 선택(조회 값과 프로시저 오프셋 표 활용) 구성
- MASM 조건 제어 흐름 지시어(32비트 모드 중심): .IF, .ELSEIF, .ELSE, .ENDIF, .WHILE, .ENDW, .REPEAT, .UNTIL, .UNTILCXZ, .BREAK, .CONTINUE 및 관계·논리·플래그 연산자(==, !=, >, >=, <, <=, &&, ||, !, CARRY?, ZERO?, SIGN?, OVERFLOW?, PARITY?) 제공
