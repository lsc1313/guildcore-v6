# GuildCore 디스코드 설치 매뉴얼
기준일: 2026-11-28 (KST) / 배포 기준: PR #78, 7da4056

## 연합별 설치 (반복 작업)
1. https://guildcore-v6.lsc1313.workers.dev/ 에 최고관리자로 로그인하고 관리 메뉴에서 연합과 게임 서버, 길드를 생성한다. 기존 연합이면 생성은 생략한다.
2. 해당 연합 옆 **디코봇 초대** 버튼으로 24시간 유효한 1회용 링크를 발급하고 서버 관리자에게 전달한다. 일반 공용 초대 링크는 연합 연결을 완료하지 못한다.
3. 서버 관리자가 링크를 열어 대상 Discord 서버를 선택하고 권한을 승인한다. 기존에 봇이 있더라도 삭제할 필요 없이 연합 전용 링크로 인증한다. 콜백의 'GuildCore 봇 설치 및 연합 연결 완료!' 메시지를 확인한다.
4. 해당 서버에서 /초기설정 을 실행하고 연결된 연합을 선택한다. 연합/서버/길드 채널 및 역할 자동 구성을 확인한다.
5. /핑, /등록, /웹핀, /보스확인으로 점검한다. 실제 알림·출석은 별도 테스트한다.

서버 ID 수동 입력 및 별도 웹 설치 승인은 폐기되었다. 이미 연결된 연합은 기존 서버에서 /초기설정을 사용한다. 임의로 /서버연결해제 또는 /초기화 하지 않는다.

## 서비스 운영자 최초 1회 설정
- Discord Developer Portal 앱 ID: 1549939082984038420.
- Bot: Public Bot ON, Requires OAuth2 Code Grant ON, Server Members Intent ON. Presence / Message Content Intent는 이번 설정 기준 OFF 유지.
- OAuth2: Public Client OFF, Redirect URI에 아래 주소 등록 및 저장.
- Guild Install 활성화, bot / applications.commands 범위 사용.
- 콜백: https://guildcore-v6.lsc1313.workers.dev/discord/install/callback
- Cloudflare Workers & Pages > guildcore-v6 > Settings > Variables and Secrets:
  - DISCORD_CLIENT_SECRET: Secret (실제 값은 문서/채팅/Git에 기록하지 않는다).
  - DISCORD_INSTALL_REDIRECT_URI: Text (위 콜백 주소와 정확히 일치).
- 기존 Discord Worker 토큰, GuildCore API 키 및 DB 바인딩은 유지한다.
- 사용자가 위 OAuth 설정을 완료했다고 보고함. 다른 연합마다 재설정할 필요 없다.

## 문제 해결
- 서버가 초대 목록에 없음: 서버 관리 권한과 로그인 계정, Guild Install 설정 확인.
- removeChild 오류: 브라우저 자동 번역을 끄고 원문 또는 시크릿 모드에서 재시도 (가능성 있는 원인, 확정 아님).
- 슬래시 명령어 없음: Discord Worker 배포 및 전역 명령 등록 작업 확인. 기존 서버 재설치 불필요.
- /초기설정 연합 목록 없음 또는 전용 링크 오류: 웹에서 발급한 링크의 OAuth 콜백 성공 여부, Code Grant ON, 콜백 주소 및 Secret 설정 확인. 연결되지 않은 경우 새 링크 발급.
- 이미 연결된 연합/서버 충돌: 기존 데이터를 초기화하지 말고 운영자가 연결 상태를 확인한다.
- 링크 만료/사용됨/콜백 실패: 새 링크 발급. 현재 구현은 인증 교환 전 링크를 사용 처리하므로 실패 시 재사용 불가.

## 검증 기록
- 숭배: 기존 연합 (alliance_002), 이번 변경 후 회귀 테스트 미실시.
- 로얄패밀리: 신규 연합 (alliance_003). 웹 초대 버튼 표시 및 /초기설정 명령 표시 확인. 초기에는 연합 자동완성 실패, Code Grant 활성화 안내 후 사용자가 '이제 되는거 같다'고 보고. 최종 콜백/채널·역할/핑/등록/웹핀/보스/알림 각각의 성공은 별도 증빙 미확인.
- 웹 배포 성공: https://github.com/lsc1313/guildcore-v6/actions/runs/46145990508
- Discord 배포 및 명령어 등록 워크플로 성공: https://github.com/lsc1313/guildcore-v6/actions/runs/46145990546
- 실제 디스코드 신규 연합 전체 기능 및 기존 연합 회귀 검증은 남아 있음.
