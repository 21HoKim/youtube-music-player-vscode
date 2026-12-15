<p align="center"><img src="media/icon.png" width="96" alt=""></p>

# YouTube Music Player for VS Code

[English](README.md) · **한국어** · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

VS Code에서 YouTube Music과 YouTube로 노래를 듣거나, YouTube로 영상을 볼 수 있어요. (비공식 확장)

![사이드바의 플레이어, 목록, 재생목록, 유튜브](docs/images/screenshots.png)

## 기능

- **찾아서 재생**: 원하는 노래와 영상을 찾아서 재생할 수 있어요.
- **YouTube Music과 비슷한 화면**: 사이드바에서 익숙한 플레이어와 재생목록, 셔플·반복을 써요.
- **VS Code 탭에서 YouTube**: 편집기 탭에서 YouTube 영상을 볼 수 있어요.
- **내 보관함**: 한 번 로그인하면 내 재생목록, 좋아요, 구독을 볼 수 있어요.
- **상태 표시줄 조작**: 상태 표시줄이나 단축키로 재생, 일시정지, 다음 곡.

## 시작하기

1. 액티비티 바의 아이콘을 눌러 사이드바를 열어요.
2. `YouTube Music 열기` 또는 `YouTube 열기`를 눌러요.
3. (선택) 오른쪽 위 사람 아이콘으로 Google 계정에 로그인해요.

**필요한 것**: Chrome, Edge, Whale, Brave, Vivaldi 중 하나. 기본 브라우저가 이 중 하나면 그걸 쓰고, 아니면 Chrome이나 Edge를 찾아요(Windows에는 Edge가 기본으로 있어요). 이 브라우저가 화면 밖에서 YouTube를 재생해서, 따로 뜨는 창은 없어요. 평소 쓰는 브라우저 프로필은 건드리지 않아요.

## 설정

| 설정 | 기본값 | 설명 |
| --- | --- | --- |
| `vscodeYoutube.player.display` | `vscode` | `vscode`: VS Code 안에서 재생 · `window`: 작은 별도 창 |
| `vscodeYoutube.browser.path` | 자동 | 플레이어로 쓸 브라우저 실행 파일 |
| `vscodeYoutube.statusBar.enabled` | `true` | 상태 표시줄 플레이어 |
| `vscodeYoutube.language` | 자동 | 화면 언어 (`ko`, `en`, `ja`, `zh-cn`). 비워 두면 VS Code 언어를 따라요 |
| `vscodeYoutube.video.fitToWindow` | `true` | 영상 페이지에서 영상만 꽉 차게 |
| `vscodeYoutube.window.closeWithVSCode` | `true` | VS Code를 닫으면 플레이어 브라우저도 닫기 |

## 명령

명령 팔레트에서 `YouTube Music Player:`로 찾을 수 있어요. 열기, 재생/일시정지, 다음, 이전, 셔플, 반복, 음소거, 볼륨 올리기·내리기·고르기, 계정, 화면 언어, PIP, 진단 정보 복사가 있어요. 단축키를 지정해 쓸 수도 있어요.

## 개인정보

- 모든 동작이 내 컴퓨터 안에서 일어나요. 외부 서버나 API를 쓰지 않고, 아무 데이터도 보내지 않아요.
- 로그인 정보는 이 확장 전용 브라우저 프로필에만 저장돼요. 로그아웃하면 그 쿠키만 지워요.
- 광고 차단, 다운로드, 재생 제한 우회 같은 기능은 없어요. 브라우저에서 YouTube를 보는 것과 같아요.

## 문제가 생기면

명령 팔레트에서 `YouTube Music Player: 진단 정보 복사`를 실행하면 상태와 최근 로그가 클립보드에 복사돼요(사용자 이름과 이메일은 가려져요). 어떤 상황이었는지와 함께 [GitHub 이슈](https://github.com/21HoKim/youtube-music-player-vscode/issues)에 남겨 주세요.

> YouTube와 YouTube Music은 Google LLC의 상표예요. 이 확장은 Google·YouTube와 관련이 없는 개인 프로젝트예요.
