# 10월 8일 수업 내용

## 1. 스택 연산과 명령어
- 런타임 스택 구조: LIFO(후입선출) 방식의 메모리 영역으로, 32비트 모드에서는 `ESP`가 스택 최상단(Top)을 가리키며 아래쪽(낮은 주소) 방향으로 성장
- `PUSH` / `POP`: 32비트 `PUSH`는 `ESP`를 4만큼 감소시킨 뒤 값을 저장하고, `POP`은 `ESP`가 가리키는 값을 꺼낸 뒤 `ESP`를 증가시킴
- 일괄 저장/복원 명령어: `PUSHFD` / `POPFD`(`EFLAGS` 저장·복원), `PUSHAD` / `POPAD`(32비트 범용 레지스터 순서대로 저장 및 역순 복원)
- 활용: 레지스터 임시 보존, 중첩 루프 카운터(`ECX`) 보관, 문자열 뒤집기 등

## 2. 프로시저 정의와 호출
- `PROC` / `ENDP`와 `RET`: 프로시저 시작과 끝을 정의하며, `RET`는 스택에 저장된 복귀 주소를 `EIP`로 꺼내 호출 지점으로 돌아감
- `CALL`과 중첩 호출: `CALL`은 다음 명령어 주소를 스택에 `PUSH`한 뒤 대상 프로시저 주소로 점프하며, 중첩 호출 시 복귀 주소들이 스택에 차례로 쌓이고 역순으로 복귀
- 인자 전달과 레지스터 보존: 레지스터로 인자를 전달하는 경우가 많으며, `USES` 지시어로 사용 레지스터를 자동 저장·복원할 수 있으나 반환값용 레지스터(`EAX` 등)는 덮어쓰지 않도록 주의

## 3. 외부 라이브러리와 Irvine32
- 링크 라이브러리와 DLL: 어셈블된 오브젝트 파일 묶음(`.lib`)을 링커가 결합해 실행 파일을 만들며, Windows 시스템 함수는 `kernel32.lib`를 거쳐 `kernel32.dll`과 연동
- Irvine32 주요 프로시저: 콘솔 입출력 및 디버깅용으로 `Clrscr`, `Crlf`, `DumpRegs`, `DumpMem`, `ReadInt`, `ReadString`, `WriteInt`, `WriteDec`, `WriteHex`, `WriteBin`, `WriteString`, `SetTextColor`, `Randomize`, `Random32`, `RandomRange`, `GetMseconds`, `Delay` 등을 제공
