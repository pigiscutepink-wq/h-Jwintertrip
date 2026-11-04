EUROPE WINTER TRIP — GitHub Pages 배포 가이드 (Firebase는 데이터 저장용)
=======================================================================
파일
  upload/index.html          사이트 본체  ← GitHub에 올림
  upload/firebase-config.js  Firebase 설정값 (이미 채워져 있음) ← GitHub에 올림
  firestore-규칙.txt          Firestore 규칙 (콘솔에 붙여넣기용) ← GitHub에 올리지 않음
  PRIVATE-민감정보-패치.json  예약번호·연락처 (사이트에서 1회 불러오기용) ← GitHub에 올리지 않음

[1] Firestore 규칙 넣기 (콘솔, 1회)
 1. Firebase 콘솔 > Firestore Database > "규칙" 탭
 2. 안의 내용을 모두 지우고 firestore-규칙.txt 내용을 붙여넣기 > "게시"

[2] GitHub에 올리기
 1. github.com 로그인 > 오른쪽 위 + > New repository
 2. 이름 입력(예: wintertrip), Public 선택 > Create repository
 3. "uploading an existing file" 클릭
 4. upload 폴더 안의 index.html, firebase-config.js 두 파일을 끌어다 놓기 (폴더째 말고 파일 2개)
 5. Commit changes

[3] 사이트 켜기
 1. 저장소 Settings > Pages
 2. Source: Deploy from a branch / Branch: main, 폴더 / (root) > Save
 3. 1~2분 뒤 https://내아이디.github.io/저장소이름/ 접속

[4] 처음 사용
 1. 접속하면 "공유 코드" 입력 (영문·숫자·-_ 12자 이상, 길고 랜덤하게)
 2. 페이지 맨 아래 "백업 불러오기" > PRIVATE-민감정보-패치.json 선택
 3. 친구에게: https://내주소/?c=공유코드  (둘이 있는 대화방에서만)

[5] 수정
 - 일정·경비·예약은 사이트에서 바로 수정 (둘 다 실시간 반영, 재배포 불필요)
 - index.html 자체를 바꿨을 때만 GitHub 저장소에서 파일을 다시 올려 덮어쓰기

[6] 주의
 - Public 저장소라 올린 두 파일은 누구나 볼 수 있어요 (금액·날짜·숙소명 포함).
 - 패치 파일, 백업 내보내기 파일은 GitHub에 올리지 마세요.
 - 공유 코드를 아는 사람은 데이터를 읽고 수정할 수 있어요.
 - 코드를 바꾸려면 브라우저 콘솔에서 localStorage.removeItem('ewt-code') 후 새로고침
