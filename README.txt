쁨 스터디 실시간 트래커 — 배포 안내

포함 파일
- index.html : 실시간 트래커 페이지
- firebase-config.js : Firebase 설정값 입력 파일
- firestore.rules : Firestore 테스트/공유 룸 규칙

설정/배포
1. https://console.firebase.google.com 에서 Firebase 프로젝트 생성
2. 프로젝트 설정 > 앱 추가 > 웹 앱을 등록하고 Firebase SDK 설정값을 복사
3. firebase-config.js의 YOUR_* 값을 실제 값으로 바꾸기
4. Firebase 콘솔 > Firestore Database > 데이터베이스 만들기
5. Firestore Rules 화면에 firestore.rules 내용 붙여넣고 게시
6. index.html과 firebase-config.js를 같은 폴더에 두고 GitHub 저장소에 업로드
7. GitHub 저장소 Settings > Pages > Deploy from a branch > main / root 선택
8. 생성된 Pages URL을 쁨1~쁨4에게 공유

참고
- Firebase 설정은 웹 앱에서 사용하는 공개 설정값이며, 보안은 Firestore Rules에서 관리합니다.
- 현재 간단한 룸 ID 방식이라 링크를 아는 사람은 누구나 체크를 수정할 수 있습니다.
- 더 안전하게 쓰려면 Firebase Authentication과 멤버별 권한 규칙을 추가하세요.
- 파일을 더블클릭(file://)로 열면 ES module이 동작하지 않을 수 있습니다. 반드시 웹 호스팅(GitHub Pages 등)에 배포하세요.
