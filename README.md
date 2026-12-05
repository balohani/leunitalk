# 르니톡 (LeuniTalk)

와우 포에버 안의 작은 채팅창에 입력한 말을, 지금 크롬에서 보고 있는 **숲(SOOP) 방송 채팅**으로 보내 주는 팬 제작 도구예요.

## 설치
1. [최신 LeuniTalk.exe 받기](https://github.com/balohani/leunitalk/releases/latest/download/LeuniTalk.exe) → 실행
   - 와우 포에버 폴더를 찾아서 애드온을 자동 설치해요.
2. 처음 한 번 크롬 확장 설치 안내를 따라 주세요.
3. 와우를 다시 켜면 '르니톡' 창이 생겨요. 제목줄에 보내는 방송이 보이고, 클릭하면 닉네임/아이디/주소로 바꿀 수 있어요.

업데이트는 르니톡을 켤 때 자동으로 확인해요.

## 개발자용
- `app/` PC 프로그램 (와우 화면 신호 읽기 + 크롬 확장 중계)
- `addon/SoopBridge/` 와우 애드온
- `extension/` 크롬 확장
- 새 버전 배포: `VERSION` 파일 숫자를 올려서 main 에 push → GitHub Actions가 exe를 빌드해 릴리스(v버전)에 올림
- 크롬 웹스토어: 정식판(세 자리 버전)이면 같은 작업이 확장 zip을 웹스토어에 올리고 심사 제출까지 함 (저장소 시크릿 `CWS_SA_KEY`, `CWS_PUBLISHER_ID`, `CWS_EXTENSION_ID` 필요, 없으면 건너뜀). 테스트판은 안 올림.
