# 이음 커넥트 (IEUM CONNECT)

경험과 전문성을 중심으로 멤버를 찾는 한인 비즈니스 네트워크 체험 사이트입니다. [모소커넥트](https://mosoconnect.com/)의 서비스 구성을 참고해 제작했습니다.

- 게시된 사이트: https://ieum-business-connect.posiheart.chatgpt.site
- 현재 배포 방식: ChatGPT Sites
- 구현: HTML, CSS, JavaScript (별도 패키지 설치·빌드 불필요)

## 주요 기능

- 이름, 영문 이름, 전문 분야, 소개, 필요한 도움으로 멤버 검색
- 지역 및 전문 분야 필터와 이름·지역별 정렬
- 멤버 프로필 상세 보기
- 관심 멤버 저장 및 저장 목록
- 내 프로필 작성·수정
- 대화 초안 생성 및 복사
- 예시 커뮤니티 대화 열람
- 모바일·데스크톱 반응형 화면

## 로컬 실행

Python 3가 설치되어 있다면 저장소 루트에서 다음 명령을 실행합니다.

```sh
python -m http.server 8000 --directory dist
```

브라우저에서 http://localhost:8000 을 엽니다. macOS/Linux에서 `python` 명령을 사용할 수 없다면 `python3`를 사용하세요.

Node.js가 설치되어 있다면 JavaScript 구문을 확인할 수 있습니다.

```sh
node --check dist/app.js
```

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `dist/index.html` | 화면 구조, 내비게이션, 검색 및 프로필 UI |
| `dist/styles.css` | 디자인과 반응형 스타일 |
| `dist/app.js` | 예시 데이터, 필터·저장·프로필·대화 초안 동작 |
| `.openai/hosting.json` | 기존 ChatGPT Sites 프로젝트 및 정적 배포 설정 |

`dist/`는 빌드 산출물 대신 직접 관리하는 웹 소스 디렉터리입니다. HTML에서 `/styles.css`, `/app.js`를 참조하므로 웹 서버의 루트에서 `dist/`를 제공해야 합니다.

## 데이터와 현재 범위

- 멤버 12명과 커뮤니티 대화는 가상 예시 데이터입니다.
- 관심 멤버와 내 프로필은 현재 브라우저의 `localStorage`에만 저장됩니다.
- 저장 키는 `ieum-saved`, `ieum-profile`입니다. 브라우저 데이터를 삭제하면 저장한 내용도 사라집니다.
- 다른 기기와 동기화되지 않으며 실제 회원가입, 서버 데이터베이스, 메시지 발송은 연결되어 있지 않습니다.
- 대화 초안은 작성·복사만 지원합니다. 클립보드 접근을 지원하지 않는 브라우저에서는 선택된 텍스트를 직접 복사할 수 있습니다.
- 지원하는 브라우저에서는 `search_members` WebMCP 도구를 점진적으로 등록합니다. 일반 이용에는 필요하지 않습니다.

## 배포 및 수정

이 저장소는 현재 게시된 Sites 소스의 사본입니다. GitHub에 커밋하는 것만으로 기존 Sites가 자동 갱신되지는 않습니다. 기존 사이트를 갱신하려면 Sites에서 해당 소스를 별도로 게시해야 합니다.

GitHub Pages와 GitHub Actions 배포는 현재 설정되어 있지 않습니다. 다른 호스팅으로 옮길 때는 해당 서비스의 기본 경로와 정적 파일 경로를 확인하세요.
