<img src="icon.png" width="96" alt="">

# Clipdeck for Windows

복사한 것을 모두 기억해 두는 Windows 클립보드 관리 앱. 트레이에 상주하고, **Ctrl+Shift+V**를 누르면 화면 아래에서 카드 줄이 올라온다. 열리자마자 타이핑하면 검색되고, Enter로 원래 쓰던 창에 붙여넣는다.

![Clipdeck 패널](screenshots/panel-light.png)

![Clipdeck 패널 (다크 모드)](screenshots/panel-dark.png)

## 받기

[Releases](https://github.com/astheboy/Clipdeck-releases/releases/latest)에서 `Clipdeck-win-x64-<버전>.zip`을 받는다.

## 설치

1. zip을 풀고 `Clipdeck.exe`를 원하는 폴더에 둔다. 예: `%LOCALAPPDATA%\Programs\Clipdeck\`
2. `Clipdeck.exe`를 실행한다. 설치 프로그램은 없다.
3. 처음 한 번은 Windows SmartScreen이 "Windows의 PC 보호"라며 막는다(서명하지 않은 개인 제작 앱). **추가 정보 → 실행**을 누른다.

요구 사항: Windows 10 22H2 또는 Windows 11, x64

## 업데이트

트레이 아이콘에서 **종료** → `Clipdeck.exe`를 새 파일로 교체 → 실행. 기록과 설정은 `%LOCALAPPDATA%\Clipdeck\`에 있어서 그대로 유지된다.

## 키

| 키 | 동작 |
|---|---|
| Ctrl+Shift+V (설정에서 바꿀 수 있음) | 패널 열기/닫기 |
| ← → | 카드 이동 |
| Enter | 원래 형식으로 붙여넣기 |
| Shift+Enter | 서식 없이(글자만) 붙여넣기 |
| Ctrl+1~9 | 보이는 n번째 카드 붙여넣기 |
| Space(검색칸이 비었을 때) / Ctrl+Y | 큰 미리보기 |
| Ctrl+P | 핀보드에 담기 / 핀보드 화면에서는 빼기 |
| Ctrl+Delete | 항목 삭제 |
| Ctrl+C | 붙여넣지 않고 클립보드에만 올리기 |
| Ctrl+S | 고른 카드를 셸프로 보내기 |
| Ctrl+F 또는 Tab (Shift로 거꾸로) | 종류 필터 전환 |
| Esc | 검색어 지우기 → 한 번 더 누르면 닫기 |

Ctrl+Shift+V는 크롬·Teams 등에서 "서식 없이 붙여넣기" 단축키다. Clipdeck이 켜져 있으면 그 대신 패널이 열리므로, 서식 없이 붙여넣으려면 패널에서 Shift+Enter를 쓴다.

## 셸프 (1.1.0)

파일·글·이미지·링크를 잠깐 올려 두는 작은 떠 있는 창. 여러 곳에서 모은 것을 한 번에 끌어다 놓을 수 있다.

- 패널과 함께 나오고, 담긴 셸프는 패널을 닫아도 다른 창 위에 남는다.
- 탐색기 파일이나 다른 앱의 글·이미지·링크를 끌어다 놓거나, 패널에서 Ctrl+S로 보낸다.
- 셸프를 잡고 끌면 전부, Alt를 누른 채 끌면 맨 위 하나만 끌린다. 폴더에 놓은 뒤 원본 옮기기를 고르면 원본은 휴지통으로 간다.
- 두 번 누르면 파일은 원본으로, 링크는 브라우저로 열린다.
- 담긴 셸프는 가장자리·모서리를 끌어 크기를 바꾼다(1.1.1). 가장자리를 두 번 누르면 기본 크기로 돌아온다.
- 여러 셸프 탭, 바탕화면에 고정, 핀보드로 저장, 7일 뒤 자동 정리. 셸프를 비워도 기록은 남는다.

## 개인정보

- 기록은 이 PC의 `%LOCALAPPDATA%\Clipdeck\`에만 저장되고, 어디로도 보내지 않는다.
- 비밀번호 관리자(KeePass 등)에서 복사한 것과 비공개 표시가 붙은 클립보드 내용은 기록하지 않는다. 설정에서 제외할 앱을 더할 수 있다.
- 완전히 지우기: 설정에서 "Windows 시작 시 자동 실행"을 끄고, 트레이에서 종료한 뒤 위 폴더를 지운다.

이 저장소는 배포용이다. 실행 파일과 안내만 있다.
