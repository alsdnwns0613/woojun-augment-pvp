# SKILL CLASH — 설정 방법

1. Firebase 콘솔에서 프로젝트 생성 → **Authentication > 로그인 방법 > 익명** 사용 설정
2. **Realtime Database** 생성 → 규칙 탭에 `database.rules.json` 내용을 붙여넣고 게시
3. 프로젝트 설정 > 웹 앱 등록 → 설정값을 `firebase-config.js`에 입력 (`databaseURL` 필수)
4. 세 파일을 같은 폴더에 두고 HTTPS 호스팅 (Firebase Hosting, Netlify, GitHub Pages 등)
   - 로컬 테스트: `npx serve .`
5. 두 기기에서 접속 → 한쪽이 방 만들기 → 코드로 입장 → 방장이 시작

## 조작
- 모바일: 왼쪽 조이스틱, 오른쪽 공격(누르고 있으면 연사)/대시
- PC: WASD 이동, Space 또는 마우스 공격, Shift 대시
- 공격은 상대 방향으로 자동 조준

## 구조와 보안
- `rooms/$code` : 방 목록용 메타(방장, 인원 2명 제한)
- `g/$code` : 상태·플레이어·HP·스킬·위치·발사체
- 규칙으로 보장: 닉네임 중복 방지, 플레이어 2명 제한, 스킬은 방장만 지급·중복 불가, 관전자 전투 쓰기 불가, HP는 상대만 1회 최대 40 감소 / 본인은 최대 15 회복(최대 150)
- 한계: 라운드 승패·스킬 추첨은 방장 클라이언트가 진행합니다. 완전한 서버 권위(방장도 조작 불가)는 Cloud Functions가 필요합니다.
